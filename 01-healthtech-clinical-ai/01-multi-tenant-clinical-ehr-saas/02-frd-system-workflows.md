# Functional Requirements & System Workflows (FRD)

## 1. Role-Based Access Control (RBAC) Matrix

| Module | Doctor | Nurse / Staff | Facility Admin | Super Admin |
| :--- | :---: | :---: | :---: | :---: |
| Patient PHI / Clinical Notes | Read / Write | Read / Limited | No | Blocked |
| Facility Billing & Plans | No | No | Read | Full |

## 2. End-to-End Clinical Workflow

<div align="center">

```mermaid
flowchart LR
    A[Patient Intake / Face Sheet] --> B[Eligibility Check]
    B --> C[Ambient AI Consultation]
    C --> D[SOAP Note & ICD-10 Draft]
    D --> E[Doctor Review & Sign-Off]
    E --> F[FHIR Write-Back & e-Rx]
```

</div>
```

## 3. API & Integration Contracts

| Integration | Protocol | Purpose |
| :--- | :--- | :--- |
| External EHR (PointClickCare / Epic) | HL7 / FHIR | Pre-visit sync & post-visit write-back |
| e-Prescribing (Surescripts) | NCPDP / REST | Electronic prescription routing |

