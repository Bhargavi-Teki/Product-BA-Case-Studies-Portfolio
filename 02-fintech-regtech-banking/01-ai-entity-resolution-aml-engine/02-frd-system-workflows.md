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
