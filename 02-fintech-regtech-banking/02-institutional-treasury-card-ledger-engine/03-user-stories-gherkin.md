
#### 4. `03-user-stories-gherkin.md`
```markdown
# Agile User Stories & Acceptance Criteria

## Epic 1: Protected Spot Execution & Treasury Reconciliation
**US-01:** As a trader, I want my gold trade rejected automatically if market slippage exceeds 0.1% during execution so that I am never filled at an unexpected price.

**Acceptance Criteria (Gherkin):**
* **Given** a user confirms a spot quote at price `P`,
* **When** the live WebSocket spot feed moves by more than `0.1%` before SQL ledger lock,
* **Then** the engine aborts execution, leaves balances unchanged, and returns a refreshed quote payload.
