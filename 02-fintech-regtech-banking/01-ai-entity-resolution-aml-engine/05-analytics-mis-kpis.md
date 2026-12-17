# Analytics, SLAs & MIS KPIs

## North Star & Operational Metrics
* **North Star Metric:** Screening API P95 Latency (Target: < 3.0 seconds).
* **Guardrail Metric:** False-Positive Escalation Rate (Target: ≥ 30% reduction vs. exact-match baseline).
* **Data Quality KPI:** ETL Deduplication Hit Rate (SHA-256 idempotency verification).

## Telemetry Event Schema
* `entity_screen_completed` (`request_id`, `latency_ms`, `match_score`, `ubo_hops_traversed`, `disposition`)
* `etl_batch_processed` (`source_name`, `records_ingested`, `duplicates_skipped`)
