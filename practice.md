# Practice

Two short drills to pressure-test your judgment before you spend hours building. Neither asks you to write a full task - each isolates a place authors most often go wrong.

1. **Audit the requirements** - read items from a real submission and flag the ones that break a workflow rule. This is the reviewer's job, and the fastest way to internalize what the checklist is actually checking for.
2. **Is it gradable?** - write a test against sample outputs and see whether it accepts the correct one and rejects the near-misses.

---

## Audit the requirements

You're the reviewer now. Each item below is something a task author actually put in a submission. Out of the 6 items, exactly **four** violate a task requirement, and **two** are correct.

### Item 1 — `instruction.md` path specification
> `"Save the cleaned data to the output folder."`

* **Verdict:** ❌ **Violates a requirement**
* **Reason:** Relative paths (like "the output folder") are banned. Every file and path in `instruction.md` must be an absolute path starting with `/app/` (or another fully qualified path) so the agent knows exactly where to read and write.
* **Fix:** Use an absolute path: `Save the cleaned data to /app/cleaned_data.csv`.

---

### Item 2 — Success criterion definition
> `"The result should be correct and well-formatted."`

* **Verdict:** ❌ **Violates a requirement**
* **Reason:** Vague and non-specific success criteria. Every success criterion must be programmatically observable, concrete, and explicitly described in `instruction.md` with an exact format (e.g., JSON schema, CSV structure, etc.). The verifier cannot programmatically grade "correct and well-formatted" without clear rules.
* **Fix:** Define exactly what "correct" and "well-formatted" mean: `Write the results to /app/output.json as a JSON object containing keys "status" (string) and "count" (integer).`

---

### Item 3 — Dependency installation in Dockerfile
> `RUN pip install pandas==2.2.2 pytest`

* **Verdict:** ❌ **Violates a requirement**
* **Reason:** Unpinned dependency. Every pip dependency (including test libraries like `pytest`) baked into `environment/Dockerfile` must be explicitly version-pinned for build reproducibility. Here, `pandas` is pinned, but `pytest` is not.
* **Fix:** Pin the `pytest` version: `RUN pip install pandas==2.2.2 pytest==8.1.1`

---

### Item 4 — Manifest metadata
> `task.toml` adds an `author_name` and `email` field.

* **Verdict:** ❌ **Violates a requirement**
* **Reason:** Manifest metadata must not contain author-identifying details (name, email). Identity is tracked outside the manifest on the platform to ensure blind reviews.
* **Fix:** Remove any custom author or identity fields from `task.toml`.

---

### Item 5 — `solve.sh` shell header
> `solve.sh` opens with `#!/bin/bash` on line 1.

* **Verdict:**  **Looks correct**
* **Reason:** A standard bash shebang is correct for `solve.sh` to guide the environment's terminal when executing the reference solution.

---

### Item 6 — Writing the verifier score
> `test.sh` writes the score with `echo 1 > /logs/verifier/reward.txt`.

* **Verdict:**  **Looks correct**
* **Reason:** The verifier must write the integer reward (1 for success, 0 for failure) directly to `/logs/verifier/reward.txt`.

---

## Is it gradable?

A success criterion is only useful if a test can check it. The grader never watches the agent work; it runs after the agent stops and inspects what's left on disk. So every criterion has to resolve to an artifact a test can open and a value it can assert on.

This is the real shape of `tests/test_outputs.py` for a task where the agent must deduplicate a CSV and write it to `/app/output/clean.csv`. 

### Golden output (produced by correct `solve.sh`)
```csv
id,sku,qty
1,A100,5
2,B200,3
3,C300,8
```

### Broken outputs to reject
* **Duplicates not removed:** Still contains duplicate entries (e.g., 4 or more lines).
* **Header renamed:** The header columns are renamed or formatted incorrectly (e.g., `product_id,sku,qty`).
* **Empty:** Contains only the header row (0 data rows).
* **Rows dropped:** Valid data rows were dropped (e.g., only 1 or 2 rows remain).

### The test implementation (`tests/test_outputs.py`)

Here is how to write the assertions to accept the golden output and programmatically reject every broken variant:

```python
import csv

def test_deduplication():
    # 1. Open the output file
    with open("/app/output/clean.csv") as f:
        rows = list(csv.reader(f))

    # 2. Extract header and data rows
    assert len(rows) > 0, "Output file is empty"
    header, data = rows[0], rows[1:]

    # 3. Assert header names match exactly (rejects Header renamed)
    assert header == ["id", "sku", "qty"], "Header columns are incorrect"

    # 4. Assert exactly three unique data rows exist (rejects Empty, Rows dropped, and Duplicates not removed)
    assert len(data) == 3, f"Expected 3 data rows, got {len(data)}"

    # 5. Assert exact contents of the dataset are present regardless of row ordering
    expected_data = {
        ("1", "A100", "5"),
        ("2", "B200", "3"),
        ("3", "C300", "8"),
    }
    actual_data = set(tuple(r) for r in data)
    assert actual_data == expected_data, "Data row contents do not match golden records"
```

If you can't write a check that separates the golden output from these near-misses, that's the signal to reshape the task — not to loosen the test.
