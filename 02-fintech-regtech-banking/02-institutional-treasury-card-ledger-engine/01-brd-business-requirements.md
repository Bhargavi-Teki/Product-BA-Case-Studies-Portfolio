# Business Requirements Document (BRD)

## 1. Business Objectives & Target Success Criteria
* **OBJ-01:** Maintain 1:1 reserve parity between circulating XDC XRC-20 tokens and vaulted physical gold reserves.
* **OBJ-02:** Execute real-time card authorizations against tokenized balances within strict webhook latency windows.

## 2. Scope Boundary (Phase 1 vs. Phase 2)
* **In-Scope (MVP):** Trade Desk (WebSocket spot feeds, spread engine), G Treasury 1:1 sync, OpenPayd/BVNK vIBANs, SQL ledger, Baanx/Simplex card webhooks, Utila MPC custody, and Elliptic AML.
* **Out-of-Scope / Phase 2:** Cross-chain liquidity pools and automated margin lending.

## 3. Compliance & Business Rules
* **BR-01 (Slippage Guard):** Any trade order experiencing >0.1% price slippage between quote and execution must be automatically rejected and re-quoted.
* **BR-02 (MPC Dual Control):** On-chain mint/burn operations require Utila MPC quorum approval and Elliptic AML clearance.
