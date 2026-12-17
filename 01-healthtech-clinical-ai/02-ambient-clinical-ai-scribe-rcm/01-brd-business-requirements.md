# Business Requirements Document (BRD)

## 1. Business Objectives & Target Success Criteria
* **OBJ-01:** Reduce manual SOAP note charting time per encounter via real-time ambient transcription and synthesis.
* **OBJ-02:** Improve billing readiness through automated ICD-10/HCC and CPT/E&M semantic code mapping.

## 2. Scope Boundary (Phased Rollout)
* **In-Scope (Phase 1 / MVP):** Doctor Module (ambient multi-speaker diarization, SOAP note synthesis, voice-command editing, OCR/CV lab digitization, billing code suggestions, EHR write-back) and Admin Module.
* **Out-of-Scope / Phase 2:** Patient-facing mobile portal, automated patient reminders, and longitudinal self-tracking dashboards.

## 3. Compliance & Business Rules
* **BR-01 (Zero-Knowledge Encryption):** All audio streams, transcripts, and PHI must be encrypted using AES-256 at rest and TLS 1.3 in transit.
* **BR-02 (Clinician-in-the-Loop Sign-Off):** No AI-generated SOAP note or billing code may be written back to the EHR without explicit physician approval.

