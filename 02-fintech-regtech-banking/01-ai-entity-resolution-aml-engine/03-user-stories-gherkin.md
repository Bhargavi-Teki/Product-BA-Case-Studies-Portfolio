
#### 4. `03-user-stories-gherkin.md`
```markdown
# Agile User Stories & Acceptance Criteria

## Epic 1: Real-Time Fuzzy Matching & UBO Traversal
**US-01:** As a compliance analyst, I want the system to flag indirect ownership links up to 2 hops in the entity graph so that hidden sanctioned beneficiaries are surfaced automatically.

**Acceptance Criteria (Gherkin):**
* **Given** an entity is submitted to `POST /v1/screen`,
* **When** a fuzzy name match meets or exceeds the `0.76` similarity threshold and connects to a sanctioned parent within 2 Neo4j hops,
* **Then** the API returns a `HIGH_RISK` disposition with the exact ownership path and calibrated confidence score within 3 seconds.
