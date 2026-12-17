# Functional Requirements & System Workflows (FRD)

## 1. Role-Based Access Control (RBAC) Matrix

| Module | Physician | Clinic Admin | Patient (Phase 2) |
| :--- | :---: | :---: | :---: |
| Ambient Audio & Raw Transcript | Full | No | No |
| SOAP Note & Billing Code Sign-Off | Full | No | Read (Summary Only) |
| Clinic Usage & Audit Logs | No | Full | No |

## 2. End-to-End Ambient Scribe & RCM Workflow

```mermaid
flowchart LR
    A[Live Consultation Audio] --> B[Multi-Speaker Diarization]
    B --> C[SOAP Note Synthesis + Voice Edits]
    C --> D[ICD-10/HCC & CPT/E&M Mapping]
    D --> E[Physician Review & Sign-Off]
    E --> F[FHIR Write-Back to Epic/Cerner/Athena]
```

## 3. API & Integration Contracts

| Integration | Protocol | Purpose |
| :--- | :--- | :--- |
| EHR Systems (Epic / Cerner / Athenahealth) | HL7 / FHIR | Pre-visit context pull & post-visit structured note write-back |
| OCR / Computer Vision Pipeline | REST / JSON | Digitizing uploaded lab reports and external PDFs |

```
### 4. `01-healthtech-clinical-ai/02-ambient-clinical-ai-scribe-rcm/03-user-stories-gherkin.md`
```markdown
# Agile User Stories & Acceptance Criteria

## Epic 1: Ambient Transcription & Voice-Command Editing
**US-01:** As a physician, I want to use voice commands to update specific sections of a drafted SOAP note so that I can finalize documentation without manual typing.

**Acceptance Criteria (Gherkin):**
* **Given** the AI scribe has generated a draft SOAP note for an encounter,
* **When** the physician issues the voice command "Add follow-up in two weeks under Plan,"
* **Then** the system parses the intent, appends the instruction to the Plan section only, and highlights the insertion for sign-off.

