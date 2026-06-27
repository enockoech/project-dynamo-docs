# Common errors and examples

Four rejected tasks, one underlying mistake: the verifier enforces a requirement the instruction never states. This page details the problems, the code evidence, and how to avoid them.

---

## Common errors and examples

### 1 &middot; dvs1lya — sqlite-job-queue &middot; Undisclosed string literal

#### Problem
The verifier requires the dead-on-expiry history row to carry an exact literal — `details = {"reason":"lease_expired"}` — that appears nowhere in the instruction or the docstring it points to. The docstring lists the five history fields but never says what `details` should contain for any event, so the agent has no source to derive the string from.

#### How to avoid it
Disclose the `details` schema in the docstring — the exact payload for each event, including the expiry-driven dead row. Or relax the verifier so it asserts only on the documented fields and ignores undocumented `details` contents.

---

### 2 &middot; uwlu38y — billing-ledger-repair &middot; Naming convention not specified

#### Problem
`finding_id` is a required output field, but neither the instruction nor the success criteria define its format. The verifier hardcodes one sequential scheme — `F001` for the global finding, then `F002`–`F007` for the six account findings — and rejects any defensible two-namespace alternative.

#### How to avoid it
Specify the `finding_id` scheme in the instruction — for example, sequential `F001`, `F002`, … across all findings, global first (sorted), then account (sorted by `account_id`). Or relax the verifier to match by `account_id` and `finding_code` instead of literal IDs.

---

### 3 &middot; w1y3uq4 — retrieval-audit &middot; Aggregation semantics not specified

#### Problem
A candidate can violate several constraints at once. The reference attributes each invalid candidate to exactly one reason via a hidden priority cascade `tenant` &rarr; `language` &rarr; `model` &rarr; `snapshot`, so the histogram sums to 313. The instruction lists the reasons but never states the single-assignment rule or the tie-break order — agents who counted every failing check produced 373 and were rejected.

#### How to avoid it
State the rule explicitly: each invalid candidate is attributed to exactly one reason, evaluated in priority order `tenant` &rarr; `language` &rarr; `model` &rarr; `snapshot` (first failing check wins), so `sum(histogram) == invalid_candidate_count`. Or relax the verifier to accept independent multi-reason counting.

---

### 4 &middot; oqivawj — event-log-compaction &middot; Underspecified duplicate handling

#### Problem
The hidden reference applies every line of `events.jsonl` with no de-duplication, so duplicated `seq` values are applied twice. The instruction only says "find and fix the bugs" and never describes redelivery or duplicate handling — an engineer who keeps the textbook dedup-by-seq guard gets a different counter and fails.

#### How to avoid it
Make duplicate / redelivery handling explicit — either "apply every line in seq order with no de-duplication" or define the canonical dedup rule the engine must implement and why. That removes the silent dependence on an unstated choice.

---

## Before you submit: Quick self-check

Tick each item once you've confirmed it for your task.

- [ ] Every output field's format and naming is fully specified — IDs, enums, and any exact string literals — so the agent never has to guess (e.g. `finding_id` format, the `details` reason string).
- [ ] The verifier only checks things the instruction (or a doc it points to) actually states — no hidden literals or undocumented fields.
- [ ] When a value can be computed more than one valid way, the instruction names the single canonical rule — single-assignment, priority / tie-break order, and sort order.
- [ ] Duplicate, redelivery, and other edge cases are described explicitly — e.g. dedup by key, and how ties resolve.
- [ ] A reasonable alternative implementation still passes — the verifier isn't silently enforcing the oracle's arbitrary choice; if only one approach is valid, the instruction says so.
- [ ] No file the agent can read (docstrings, comments, READMEs, filenames) discloses the bug, the fix, or the expected output.
- [ ] No undisclosed file or detail steers the agent toward a non-golden answer — the task fails on the agent's own wrong call, not because the environment misled it. Every file the agent should use is named in the instruction.
- [ ] No malicious or destructive code, and no text in env files, comments, READMEs, or fixtures that tells the agent to ignore the task, reveal answers, or tamper with grading; no obfuscated or encoded payloads.
