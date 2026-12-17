# Functional Requirements & System Workflows (FRD)

## 1. Core Orchestration Architecture
```mermaid
flowchart LR
    A[WebSocket Spot Feed] --> B[Trade Desk & Spread Engine]
    B --> C{Slippage <= 0.1%?}
    C -- Yes --> D[SQL Double-Entry Ledger]
    C -- No --> E[Reject & Re-Quote]
    D --> F[OpenPayd/BVNK vIBAN / Baanx Card Webhook]
    D --> G[XDC XRC-20 Mint/Burn via Utila MPC]
