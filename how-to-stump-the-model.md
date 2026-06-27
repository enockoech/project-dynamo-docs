# Project Dynamo Training: How to Stump the Model

Source: Handshake platform assessment (~25 min training). Covers difficulty bar, strategies, fairness, and real task analysis.

---

## The Difficulty Bar

A task must produce **at least 4 valid failures out of 8 trials**, measured with **GPT-5.4 at extra-high reasoning effort**. Only genuine failures count — timeouts, infrastructure errors, and misaligned instructions/verifiers do not. Any failure due to misalignment is blocking and must be fixed first.

### The Evaluation Pipeline

* **Stage 1 (pass@2):** Two trials check for at least one valid failure, with an LLM analysis of the runs.
* **Stage 2 (pass@8):** After Stage 1 succeeds, eight new trials run; you need at least 4 valid failures here.
Submission is blocked until all checks are cleared.

### The Core Philosophy

A hard task does not depend on the model *not knowing* something. It depends on the model being **confidently wrong**: running the obvious solution, getting output that looks right, and committing to it.

Obscurity is not difficulty. If a senior engineer in that domain could say "oh, that's the ___ bug" in one sentence, the model can too.

Quick test before you build: read your proposal. If a senior engineer could name the trick from your description, the model can too. Back to the drawing board.

---

## Signals That Make a Task TOO EASY

These are what NOT to do:

1. **Output is a single value with a forgiving tolerance** — model can approximate without real reasoning
2. **Hard for a human specialist but routine for a frontier model** — models have read every textbook, CVE, and blog
3. **The trap is a named bug/attack the model recognizes on sight** — if it has a name, the model knows the fix
4. **An oracle in the environment lets the model self-check** — model iterates until it matches, defeating the trap
5. **The instruction spells out the intended method or algorithm** — overspecified, grading should be on WHAT not HOW

NOT real signals (don't worry about these): task being in Security category, instruction under 1500 tokens, using synthetic data.

---

## The #1 Trap: The Named Gotcha

If a specialist can name the bug, so can the model. The most common reason a polished proposal comes back too easy: the trap is a recognizable, nameable concept the model has read about. It identifies it on sight and applies the standard fix.

### Example: NFC/NFKC Username Normalization

Before (too easy): Find and fix an account service that de-duplicates usernames with NFC normalization but resolves identities with NFKC, allowing impersonation collision. This is a famous named bug the model spots instantly and fixes in one line.

### How to Harden It

1. Stop asking the model to FIND a nameable bug. Reframe the goal to correct behavior.
2. Remove any mention of normalization from the instruction entirely.
3. Ship a seed set the naive rule resolves 100% correctly.
4. Grade on hidden confusables from scripts the seed never shows.
5. Grade exact resolution outcomes across many hidden pairs.
6. Make the collision observable only through downstream behavior.

### Other Named Gotchas to Avoid

- ECDSA biased-nonce key recovery (Hidden Number Problem via LLL lattice reduction)
- Async CDC-RIFO repair (canonical fix through two-flop synchronizer)
- Quartic-oscillator eigenvalue (shooting + Numerov, standard computational physics)

---

## Valid Strategies to Make a Frontier Model Fail

Beyond the core five strategies, these patterns work:

### A. No Single Wrong Line (Emergent / Cross-Component / Timing)
Models find a faulty line; they struggle when no file is wrong and the defect lives only in the interaction. Example: a work-queue task where a stale lease completion recycles a token already reissued to another task. No exception, no error counter, every component locally correct. Use it: design emergent effects (concurrency, event ordering, recycled-resource aliasing); seed the trace so the outcome is deterministic to grade.

### B. Bug-for-Bug Preservation (The Helpfulness Trap)
Models are trained to improve; tell them to preserve an exact quirk and the instinct to "fix" it breaks the requirement. Use it: require exact reproduction of legacy behavior, warts included, graded against the legacy output.

### C. Minimal-Diff / "Nothing to Change Here"
Models over-edit and break hidden invariants. Use it: make the correct change tiny or absent and grade the whole surface. Include a path where the right answer is "no change needed."

### D. Spec-by-Environment (Underspecified on Purpose)
Models lean on the prompt; put the real contract in an opaque artifact they must reverse-engineer. Use it: keep the prompt about WHAT, never HOW.

### E. Defeat the Iterate-Test-Fix Loop
Agents converge by chasing a passing signal and the loop can't self-correct. Use it: ensure nothing in the environment tells the agent it is wrong; pair with the silent trap and a hidden verifier.

### Summary: Valid vs Invalid Hardening Patterns

| VALID | INVALID |
|-------|---------|
| Making the correct fix a tiny change graded by hidden regressions | Requiring a rarely used programming language |
| Putting the real spec in an artifact the agent must reverse-engineer | Making the instruction much longer |
| Removing any in-environment signal that the answer is wrong | Grading a larger number of files (volume = busywork) |
| Requiring exact bug-for-bug preservation of legacy behavior | |
| An emergent bug with no single wrong line where only the interaction is wrong | |

---

## Fairness

Hard must also be FAIR. A correct, fully-compliant solution must pass.

### Hidden Cases: Fair vs Unfair

The rule: every graded case must be unambiguously determined by the instruction. You may decline to show an example of every case, but you may not grade behavior the prompt doesn't specify or contradicts.

| FAIR | UNFAIR |
|------|--------|
| "Decode every record type the format supports" and sample shows one. Grading others is fair because careful reading requires them. | "Produce the report for the provided log" and verifier grades a different log. |
| | Verifier checks a column/field/behavior the instruction never mentions. |

Fix for unfair cases: state the generality of the property ("must handle all X the format allows") so hidden cases become instruction-defined.

### Exact Grading: When Strict Precision Is Fair

| FAIR exact/tight | UNFAIR |
|------------------|--------|
| Discrete outputs: integer counts, class IDs, exact-dollar amounts, decisions | A float with no stated precision graded to 1e-9 |
| Instruction explicitly states precision ("round to 4 decimals") | No stated precision and no calibration against valid alternatives |
| Band calibrated so every valid method passes while requirement-violating method fails (e.g. 0.02 tolerance) | |

One-line test: could a careful engineer who follows your instruction exactly still fail your verifier? If yes, it's unfair.

### When Is Strict Exact Precision Fair?

When the value is discrete (integers / counts / class IDs / exact dollars) OR the instruction explicitly states the required precision. Otherwise, leave numerical room.

---

## Real Task Analysis (at least 4 failures of 8, actually stumped Opus 4.8 / GPT-5.4)

### Instruction A: Fintech Feature-Engineering Pipeline

Silent trap. Pipeline runs without errors, emits plausible feature matrix either way. Timezone bug: UTC timestamps mapped to US timezones shift which transactions fall inside rolling windows. Model runs obvious approach, gets plausible numbers, nothing signals it's wrong.

**Strategy:** Silent trap + defeat iterate-test-fix loop + timezone weak spot.

### Instruction B: Multi-Constellation GNSS Binary-Log Decoder

Graded on logs the sample never shows (other constellations and eras). Decoder tool absent at grading. Solution that reproduces the sample under-generalizes with no oracle to catch it.

**Strategy:** Spec-by-environment + seed/stress split.

### Instruction C: Model-Serving Preprocessing Recovery

The obvious move is to trust schema.json (operator's doc) but it has drifted. True preprocessing must be derived from fit sample and model's expected stats. Model follows the doc, gets predictions with no error, but predictions don't match.

**Strategy:** Spec-by-environment + silent trap.

---

## Seed Data Strategy

### Most Effective Use of Seed Data

Ship seed inputs the naive approach reproduces perfectly and grade on cases the instructions fully define but the seeds never show. Seeds pass with naive implementation; hidden stress cases fail it.

- Provide no data at all: too vague
- Hidden cases that contradict instructions: unfair
- Include reference output alongside samples: trivially easy

---

## Self-Check Before Building

Would a frontier model run the obvious thing, see plausible output, and commit to a wrong answer? If yes, it clears the bar.

## Additional Weak Spots (No Taxonomy Home)

- Time / timezone / time-complexity / calendar arithmetic
- Stateful protocol / handshake correctness
- Concurrency & synchronization debugging
- Reverse engineering / compilers / calendars

---

## Apply-It: Hardening Proposals

### Hardening a Quartic Oscillator Task (too easy)

Problem: Shooting with Numerov is a textbook recipe the model executes in one pass. Single eigenvalue with tolerance means even imprecise answers pass.

Fix: Remove the method from instruction. Give a compiled solver binary that works on simple cases but silently gives wrong eigenvalues for anharmonic potentials (adaptive step size bug). Agent must reverse engineer rather than run known recipe. Grade on a family of potentials across coupling strengths where naive fixed-step approach produces plausible but wrong answers for strong coupling. Tighten tolerance so under-resolved solutions fail.

### Turning HTTP Log Parsing into a Trap

Give a sample log from a single timezone and a parser that handles it perfectly. Instruction asks for per-endpoint counts, unique IPs, response time percentiles. Each log line has an undocumented timezone header buried in it. On single-timezone sample the naive parser ignores the header and produces correct numbers. On hidden grading logs with mixed timezones the same parser silently buckets requests into wrong hours. No error raised, nothing says the answer is wrong. Model commits to plausible but incorrect output. Instruction fully defines behavior, just never shows a multi-timezone example.

**Strategies:** Seed/stress split + silent trap + defeat iterate-test-fix loop.
