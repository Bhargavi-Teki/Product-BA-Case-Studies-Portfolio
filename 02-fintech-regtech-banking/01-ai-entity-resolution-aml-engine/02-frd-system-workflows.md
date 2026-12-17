# Functional Requirements & System Workflows (FRD)

## 1. Screening & Entity Resolution Pipeline
```mermaid
flowchart LR
    A[Client Request: POST /v1/screen] --> B[FastAPI asyncio.gather]
    B --> C[OpenSearch + rapidfuzz 0.76]
    B --> D[Neo4j 2-Hop UBO Graph]
    C --> E[Jurisdiction Calibration & Risk Score]
    D --> E
    E --> F[Ranked JSON Response < 3s P95]
```
## 2. API & Data Contracts

| Endpoint / Service | Method / Protocol | Purpose & Key Constraint |
| :--- | :--- | :--- |
| `/v1/screen` | POST (REST/JSON) | Parallel sanctions & UBO screening; target P95 < 3.0s |
| `/v1/health` | GET (REST/JSON) | Dependency liveness check (OpenSearch, Neo4j, Postgres) |
| ETL Pipeline | Batch / Streaming | SHA-256 record deduplication & MD5 deterministic GEID assignment |
