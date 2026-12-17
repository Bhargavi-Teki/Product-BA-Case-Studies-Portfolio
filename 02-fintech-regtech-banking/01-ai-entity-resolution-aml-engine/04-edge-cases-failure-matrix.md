# Edge Cases & Failure-Mode Matrix

| ID | Scenario | Trigger | System Fallback Behavior | Audit / Alert |
| :--- | :--- | :--- | :--- | :--- |
| **EC-01** | Downstream Graph Timeout | Neo4j exceeds 2.2s query budget during `asyncio.gather` | Return OpenSearch sanctions result with `ubo_status: "PARTIAL_TIMEOUT"` flag; never silently clear | Emit P1 latency metric & retry async |
| **EC-02** | Duplicate ETL Payload | Upstream registry re-sends identical entity batch | Match existing SHA-256 hash and skip insert (idempotent no-op) | Log skipped record count |
| **EC-03** | Transliteration / Short Name Collision | 3-character acronym triggers false-positive ≥ 0.76 | Require secondary jurisdiction/DOB match before escalating to `HIGH_RISK` | Route to manual review queue |
