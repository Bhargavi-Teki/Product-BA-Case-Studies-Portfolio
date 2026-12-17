# Business Requirements Document (BRD)

## 1. Business Objectives & Target Success Criteria
* **OBJ-01:** Deliver real-time entity screening responses within a sub-3s P95 latency SLA.
* **OBJ-02:** Reduce false-positive AML alerts via calibrated fuzzy matching and deterministic entity deduplication.

## 2. Scope Boundary (Phase 1 vs. Phase 2)
* **In-Scope (MVP):** Real-time screening API (`POST /v1/screen`), Neo4j 2-hop UBO graph traversal, `rapidfuzz` scoring (0.76 threshold), SHA-256 idempotent ETL ingestion, and health monitoring (`GET /v1/health`).
* **Out-of-Scope / Phase 2:** Automated SAR narrative drafting and continuous real-time adverse media streaming.

## 3. Compliance & Business Rules
* **BR-01 (Idempotent Ingestion):** Every ingested entity record must be hashed via SHA-256 to prevent duplicate graph nodes.
* **BR-02 (Jurisdiction Calibration):** Name-matching confidence scores must apply Jaro-Winkler calibration adjustments based on matching/mismatching jurisdictions (+0.08 / -0.10).
