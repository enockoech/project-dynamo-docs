# Implementation Plan: Retrieval Ranking Eval (dynamo-p6ad08c)

## Overview
Fix three interacting silent bugs in a hybrid retrieval benchmark pipeline (BM25 + dense, fused via RRF). Agent must fix all three and produce a corrected recommendation JSON.

## The Three Bugs

### Bug 1: RRF Rank Inversion (top-10 copy-paste)
- **Correct:** `rrf_score(doc) = 1/(60 + bm25_rank) + 1/(60 + dense_rank)`
- **Buggy:** For docs in dense's top-10, the BM25 rank lookup accidentally uses `dense_rank` instead of `bm25_rank` (variable name copy-paste). This double-counts dense's contribution for its top-10 docs, inflating their fused scores.
- **Effect:** Hybrid ranking is corrupted — dense's top-10 get artificially boosted.
- **Fix:** Use the correct rank variable for the BM25 term.

### Bug 2: NDCG Discount Off-by-One
- **Correct (canonical):** Discount = `1/log2(rank + 1)` where rank is 1-indexed → position 1 gets log2(2)=1.0
- **Buggy:** Dense's NDCG computation uses `1/log2(rank + 2)` → position 1 gets log2(3)=0.631 (37% heavier discount). BM25 uses the correct formula.
- **Effect:** Dense's NDCG is systematically undervalued, potentially flipping the best-single-method comparison.
- **Fix:** Change `rank + 2` to `rank + 1` in dense's discount.
- **Note:** Both DCG and IDCG use the same (buggy) formula, but the RATIO still differs from correct NDCG because the discount curve shape changes differently for non-ideal rankings.

### Bug 3: Minhash Dedup False Positives in Qrels
- **Correct:** Minhash LSH dedup should only collapse near-duplicate passages (Jaccard > 0.8) in qrels.
- **Buggy:** LSH banding parameters (too many bands / too few rows) lower the effective Jaccard threshold to ~0.3, causing false-positive "near-duplicate" pairs. When a relevant doc is falsely paired with an irrelevant doc, the relevant doc gets dropped from qrels.
- **Effect:** ~1-2 unique relevant docs dropped per query, silently capping Recall@k.
- **Fix:** Correct the LSH banding parameters (fewer bands, more rows per band) to match the intended 0.8 threshold.

### How They Compound
1. Minhash dedup drops relevant docs → Recall@k denominator shrinks → Recall values change
2. Changed relevant set changes which docs count for NDCG → NDCG values shift
3. RRF rank inversion changes hybrid ranking → different docs surface in top-k → both Recall and NDCG for hybrid change
4. NDCG off-by-one changes dense's NDCG → may flip best-single-method verdict
5. Final recommendation JSON only matches when ALL THREE are fixed simultaneously

## File Inventory (build order)

```
task/
├── environment/data/
│   ├── generate_data.py      # Script to create synthetic corpus (run once, output committed)
│   ├── queries.csv           # 200 queries: query_id, query_text
│   ├── passages.csv          # 5000 passages: passage_id, passage_text
│   ├── qrels.csv             # Ground truth: query_id, passage_id, relevance (0/1)
│   ├── bm25_scores.csv       # Precomputed: query_id, passage_id, bm25_score
│   ├── dense_scores.csv      # Precomputed: query_id, passage_id, dense_score
│   ├── config.json           # Metric params: k values, RRF k=60, thresholds
│   └── pipeline.py           # BUGGY benchmark pipeline (runs in agent container)
├── environment/
│   └── Dockerfile            # Agent container: Python + pandas + numpy + data
├── solution/
│   ├── solve.py              # Reference solution: fixes all 3 bugs
│   └── solve.sh              # Calls solve.py
├── tests/
│   ├── Dockerfile            # Verifier container: pytest + pandas + numpy
│   ├── test.sh               # Runs pytest, writes reward.txt
│   ├── test_outputs.py       # Verifier: recomputes correct metrics, compares JSON
│   ├── queries.csv           # Same data files (baked into verifier)
│   ├── passages.csv
│   ├── qrels.csv             # RAW qrels (pre-dedup) — verifier reads correct version
│   ├── bm25_scores.csv
│   ├── dense_scores.csv
│   └── config.json
├── instruction.md            # Agent-facing prompt
└── task.toml                 # Manifest
```

## Data Generation Strategy

### Corpus Design
- **200 queries**: synthetic Q&A style (e.g., "What is gradient descent?", "How does attention work?")
- **5000 passages**: synthetic knowledge-base passages, ~50-100 words each
- **~5 relevant passages per query** (1000 qrel entries), some deliberately near-duplicate
- **Near-duplicates**: ~10 pairs of passages with Jaccard > 0.8 (intentional, for dedup to work correctly on)
- **~50 other passages with moderate similarity** (Jaccard 0.3-0.5) that should NOT be deduped (the bug wrongly dedupes these)

### Precomputed Rankings
- BM25 scores: computed using rank-bm25 library (or simple TF-IDF proxy for reproducibility)
- Dense scores: computed using random embeddings seeded deterministically (or sentence-transformers if available)
- Both stored as CSV: query_id, passage_id, score
- Rankings derived from scores at runtime (sort by score desc, tie-break by passage_id)

### Why Precomputed?
Per advisory feedback: independently reimplemented BM25/embeddings could diverge beyond tolerance. Shipping precomputed scores ensures agent and verifier get identical rankings.

## Pipeline Design (environment/data/pipeline.py)

```
LOAD: queries.csv, passages.csv, qrels.csv, bm25_scores.csv, dense_scores.csv, config.json
  ↓
STEP 1: Minhash dedup on qrels (BUG 3)
  - Build minhash signatures for all passages in qrels
  - LSH banding with BUGGY parameters (false positives)
  - Remove "near-duplicate" relevant docs from qrels
  ↓
STEP 2: Build ranked lists from precomputed scores
  - bm25_ranked[q] = sorted passages by bm25_score (tie-break: passage_id asc)
  - dense_ranked[q] = sorted passages by dense_score (tie-break: passage_id asc)
  ↓
STEP 3: RRF fusion (BUG 1)
  - For each query: fuse bm25_ranked and dense_ranked
  - BUG: top-10 dense docs use dense_rank for BM25 term too
  ↓
STEP 4: Compute metrics (BUG 2)
  - Recall@10 for each method (using deduped qrels from Step 1)
  - NDCG@10 for each method
    - BUG: dense uses log2(rank+2) instead of log2(rank+1)
  ↓
STEP 5: Generate recommendation
  - Compare metrics → best single method
  - If hybrid beats both singles → "deploy_hybrid"
  - Else → "use_[best_single]"
  ↓
OUTPUT: /app/recommendation.json
```

### Output JSON Structure
```json
{
  "recommendation": "deploy_hybrid",
  "best_single_method": "dense",
  "metrics": {
    "bm25": {"recall_at_10": 0.123456, "ndcg_at_10": 0.789012},
    "dense": {"recall_at_10": 0.234567, "ndcg_at_10": 0.890123},
    "hybrid": {"recall_at_10": 0.345678, "ndcg_at_10": 0.901234}
  },
  "per_query": {
    "q001": {
      "bm25": {"recall_at_10": 0.2, "ndcg_at_10": 0.5},
      "dense": {"recall_at_10": 0.4, "ndcg_at_10": 0.6},
      "hybrid": {"recall_at_10": 0.4, "ndcg_at_10": 0.7}
    }
  }
}
```

## Solution Design (solution/solve.py)

Identical structure to pipeline.py but with all three bugs fixed:
1. Minhash LSH with correct banding parameters (threshold 0.8)
2. RRF fusion with correct rank variable
3. NDCG with correct log2(rank+1) discount for all methods

Writes corrected `/app/recommendation.json`.

## Test Design (tests/test_outputs.py)

The verifier recomputes the ENTIRE metric suite from scratch using the raw qrels (pre-dedup) and precomputed scores. Then compares against agent's recommendation.json.

### Test Assertions
1. **test_json_exists** — `/app/recommendation.json` exists and is valid JSON
2. **test_recommendation_field** — `recommendation` is one of: "deploy_hybrid", "use_bm25", "use_dense"
3. **test_best_single_field** — `best_single_method` matches recomputed best single
4. **test_recall_bm25** — BM25 Recall@10 matches within 1e-6
5. **test_recall_dense** — Dense Recall@10 matches within 1e-6
6. **test_recall_hybrid** — Hybrid Recall@10 matches within 1e-6
7. **test_ndcg_bm25** — BM25 NDCG@10 matches within 1e-6
8. **test_ndcg_dense** — Dense NDCG@10 matches within 1e-6
9. **test_ndcg_hybrid** — Hybrid NDCG@10 matches within 1e-6
10. **test_recommendation_correct** — Final recommendation matches reference

### Verifier Reference Implementation
- Reads RAW qrels.csv (not deduped)
- Applies CORRECT minhash dedup (threshold 0.8)
- Computes correct RRF fusion
- Computes correct NDCG (log2(rank+1) for all)
- Compares discrete fields exactly, float fields with 1e-6 tolerance

## Dockerfiles

### environment/Dockerfile (Agent Container)
```dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y python3 python3-pip python3-venv && rm -rf /var/lib/apt/lists/*
RUN pip3 install --no-cache-dir --break-system-packages pandas==2.2.3 numpy==2.1.3
COPY data /app/data
WORKDIR /app
```

### tests/Dockerfile (Verifier Container)
```dockerfile
FROM python:3.13-slim-bookworm
RUN pip install --no-cache-dir pytest==8.4.1 pytest-json-ctrf==0.3.5 pandas==2.2.3 numpy==2.1.3
COPY . /tests/
RUN mkdir -p /app
```

## Instruction.md (Draft)

```
A hybrid retrieval benchmark at `/app/data/pipeline.py` evaluates BM25, dense embedding, and RRF-fused retrieval methods on a Q&A passage corpus. It reads precomputed scores from `/app/data/bm25_scores.csv` and `/app/data/dense_scores.csv`, relevance judgments from `/app/data/qrels.csv`, and configuration from `/app/data/config.json`. The pipeline runs without errors but contains three silent bugs introduced during a recent refactor that produce an incorrect deployment recommendation.

Fix all three bugs and write the corrected recommendation to `/app/features.parquet`... 

Actually — write to `/app/recommendation.json`. The output must be valid JSON with the structure: recommendation (string), best_single_method (string), metrics (object with per-method recall_at_10 and ndcg_at_10), and per_query (object with per-query metrics for each method).

Metric conventions are defined in config.json: RRF k=60, NDCG uses binary gain with log2(rank+1) discount (rank 1-indexed), Recall@10 denominator is total relevant docs per query after correct near-duplicate deduplication, tie-breaking by passage_id ascending.

Run the pipeline with: `python3 /app/data/pipeline.py`

You have 1200 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
```

## task.toml Key Fields
- `name = "dynamo/retrieval-ranking-eval"`
- `artifacts = ["/app/recommendation.json"]`
- `domain = "ML & AI Systems"`
- `expert_time_estimate_hours = 4`
- `agent.timeout_sec = 1200`
- `verifier.timeout_sec = 300`
- `cpus = 1, memory_mb = 2048, gpus = 0`

## Build Order (what depends on what)

| Step | File(s) | Depends On | Notes |
|------|---------|------------|-------|
| 1 | `generate_data.py` → outputs all CSVs + config.json | Nothing | Run once, commit outputs |
| 2 | `environment/data/pipeline.py` | Step 1 (data files) | The buggy pipeline |
| 3 | `solution/solve.py` | Step 1 + 2 | Reference solution |
| 4 | `tests/test_outputs.py` | Step 1 + 3 | Verifier with reference impl |
| 5 | `tests/test.sh` | Step 4 | Reward writer |
| 6 | `environment/Dockerfile` | Step 1 + 2 | Agent container |
| 7 | `tests/Dockerfile` | Step 4 + 5 + data | Verifier container |
| 8 | `instruction.md` | Steps 1-7 | Agent prompt |
| 9 | `task.toml` | All above | Manifest |
| 10 | Oracle gate | All above | `harbor run -p . --agent oracle` then `--agent nop` |

## Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Minhash dedup nondeterminism | Use fixed random seed, deterministic hash functions |
| BM25/dense score computation not available in Docker | Precompute and ship as CSV (already planned) |
| NDCG off-by-one too subtle (agents might not notice) | The effect is 37% at position 1 — clearly visible in per-query metrics |
| RRF rank inversion only affects top-10 (might be too narrow) | Ensure corpus has enough queries where top-10 inversion changes hybrid metrics |
| Corpus too large → build/runtime too slow | 200 queries × 5k passages = ~1M score pairs, runs in <10s |
| Agent could bypass by recomputing from scratch | Raw qrels look fine; the dedup bug is in pipeline code that must be read and understood |
| Tolerance issues | 1e-6 is safe — all computations are simple arithmetic on precomputed scores |
