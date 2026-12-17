# Analytics, SLAs & MIS KPIs

## North Star & Operational Metrics
* **North Star Metric:** SQL-to-On-Chain Reserve Reconciliation Parity (Target: 100% end-of-day match).
* **Guardrail Metric:** Card Authorization Decline Rate Due to Webhook Timeout (Target: < 0.2%).
* **Execution KPI:** Slippage-Triggered Trade Reject Rate during peak volatility.

## Telemetry Event Schema
* `trade_executed` (`order_id`, `spot_price`, `quoted_price`, `slippage_bps`, `spread_usd`)
* `card_auth_webhook` (`tx_id`, `latency_ms`, `decision`, `ledger_lock_status`)
