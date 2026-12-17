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
