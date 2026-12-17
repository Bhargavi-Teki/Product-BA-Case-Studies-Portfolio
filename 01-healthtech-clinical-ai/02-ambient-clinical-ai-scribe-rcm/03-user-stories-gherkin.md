
### 4. `01-healthtech-clinical-ai/02-ambient-clinical-ai-scribe-rcm/03-user-stories-gherkin.md`
```markdown
# Agile User Stories & Acceptance Criteria

## Epic 1: Ambient Transcription & Voice-Command Editing
**US-01:** As a physician, I want to use voice commands to update specific sections of a drafted SOAP note so that I can finalize documentation without manual typing.

**Acceptance Criteria (Gherkin):**
* **Given** the AI scribe has generated a draft SOAP note for an encounter,
* **When** the physician issues the voice command "Add follow-up in two weeks under Plan,"
* **Then** the system parses the intent, appends the instruction to the Plan section only, and highlights the insertion for sign-off.
