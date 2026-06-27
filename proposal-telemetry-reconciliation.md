Category: Software Engineering
Sub-Category: Scripting and Automation

## Why is this task genuinely difficult?

A Site Reliability Engineer maintains a Python telemetry reconciliation script at `/app/reconcile.py` that processes raw deployment event logs (`/app/data/events.jsonl`) into a structured health report (`/app/deployment_report.json`). The script runs without errors and produces a report that looks internally consistent — plausible timings, reasonable counts, balanced health scores — but three compounding defects in how the script handles event semantics silently corrupt the output. None of them raise an exception, and the report looks correct whether or not they are fixed.

This is the real work of SRE and DevOps automation engineers who maintain observability pipelines: diagnosing silent data-quality regressions in event-processing scripts after a refactor, where the pipeline never crashes but the numbers it emits are wrong in ways that only surface when correlated against ground truth. The data is synthetic but realistically structured: 60 multi-region deployments across 4 services, 3000+ telemetry events with async delivery delays (events written out of timestamp order), retry events, multi-service deployment stages, and varying deployment durations.

The key reasoning pitfalls:

1. **Events carry two timestamps — `event_time` (when the event occurred) and `ingested_at` (when the monitoring system received it).** All downstream computations (deduplication, stage boundary detection, health windows) must use `event_time`, but the script processes events in file order and windows them by `ingested_at`. On the sample data, ingestion delay is negligible, so both timestamps are effectively identical. On the hidden grading data, async delivery delays of 30-120 seconds cause events to land out of order, and ingestion-time windowing silently shifts events across stage boundaries and dedup windows.

2. **A deployment stage is only complete when ALL participating services report completion.** The stage end time is the latest service completion, not the first. The script marks a stage complete on the first `stage_done` event and records that event's timestamp. Sample deployments are single-service, so first completion equals last completion. Hidden deployments have 3-5 services per stage, where early completion gives stage durations that are wrong by minutes but look plausible.

3. **The health score is a rolling success ratio over the last 20 events per deployment (by event time).** The script computes a cumulative ratio over all events from the start of the deployment. Sample deployments are short (8-12 events), so the rolling window never truncates and cumulative equals rolling. Hidden deployments have 40-80 events, where the cumulative ratio lags the rolling ratio and masks recent degradation.

Each defect alone produces plausible numbers. They compound: processing in ingestion order changes which events fall inside dedup windows, which changes which events are kept, which changes the event stream fed into stage detection and health computation. A model that fixes the timestamp issue but not the stage completion logic still gets wrong stage boundaries, because correctly ordered events now reveal multi-service stages that the misordered events hid. The only path to a correct report is independently re-deriving every computation from first principles over the raw events sorted by `event_time`.

## What is the intended solution approach?

The agent must audit the reconciliation script as a streaming data processor and independently re-derive each computation from the raw events. The key insight is that the three defects are not independent: they compound across pipeline stages, so fixing them one at a time without understanding the interactions still produces wrong output. The correct approach is to first establish the canonical event ordering (by `event_time`), then reconstruct per-service stage boundaries using the latest completion time across services, then compute the rolling health window over the correctly ordered, correctly deduplicated event stream. The agent should validate intermediate values (per-stage event counts, dedup counts, health score inputs) against a mental model of what the correct numbers should be, since no in-environment oracle exists to self-check. A qualified SRE who holds this design lands it in about four focused hours.

## How will the solution be verified?

The agent runs the corrected script to write `/app/deployment_report.json`. The report carries the full per-deployment, per-stage breakdown: stage start/end times (ISO-8601), durations (seconds), participating service list, stage status (`complete` / `incomplete` / `failed`), and a deployment-level health score (float 0.0–1.0).

The verifier independently recomputes the correct report at verify time from the same raw events via a separate reference implementation in the verifier image, then compares field by field. Discrete fields (stage status, service lists) are compared by exact set equality. Timestamp fields are compared by exact string match (ISO-8601 format pinned in the instruction). Float fields (durations, health scores) use an absolute tolerance of 1e-6, which absorbs floating-point operation-order differences between two correct implementations while rejecting each defect, since every defect shifts values by far more than 1e-6 (the timestamp ordering defect alone shifts stage durations by tens of seconds).

Because the three defects compound across pipeline stages, all three must be fixed simultaneously for the full report to match. A solution that fixes any subset still fails on the per-stage and per-deployment fields affected by the remaining defects.

## Category and sub-category justification

This task belongs in Software Engineering / Scripting and Automation because the core work is repairing a Python data-processing script that aggregates structured event logs into a JSON report. The agent reads, debugs, and corrects a real automation script in a terminal environment, working with file I/O, JSON processing, timestamp handling, and multi-step reasoning about data flow semantics. This is the daily work of DevOps and SRE engineers who maintain telemetry reconciliation and observability reporting pipelines.
