# Edge Cases & Failure-Mode Matrix

| ID | Scenario | Trigger | System Fallback Behavior | Audit / Alert |
| :--- | :--- | :--- | :--- | :--- |
| **EC-01** | Card Webhook Latency | Baanx auth webhook approaches timeout | Respond with safe decline if SQL balance lock cannot complete in SLA window | Log `AUTH_TIMEOUT` & alert ops |
| **EC-02** | SQL-to-Chain Drift | XDC mint/burn tx confirms late or reverts | Place treasury bucket in `RECONCILIATION_HOLD`; freeze outbound withdrawals until matched | Trigger P1 treasury alert |
| **EC-03** | AML Screening Flag | Elliptic flags incoming wallet/vIBAN transfer | Quarantine funds in suspense ledger; generate SAR review ticket | Notify compliance officer |
