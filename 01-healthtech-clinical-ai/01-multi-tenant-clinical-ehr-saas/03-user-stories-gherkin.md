# Agile User Stories & Acceptance Criteria

## Epic 1: Ambient Clinical Documentation & Safety
**US-01:** As a physician, I want the AI scribe to flag severe drug-allergy interactions before I transmit a prescription so that medication errors are prevented.

**Acceptance Criteria (Gherkin):**
* **Given** a patient has a documented Penicillin allergy in their Face Sheet,
* **When** the physician selects Amoxicillin in the digital prescription screen,
* **Then** the system blocks transmission and triggers a critical interaction alert modal requiring manual modification or documented override.

