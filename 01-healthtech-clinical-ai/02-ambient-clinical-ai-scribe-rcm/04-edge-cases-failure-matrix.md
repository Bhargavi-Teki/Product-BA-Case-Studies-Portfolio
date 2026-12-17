# Edge Cases & Failure-Mode Matrix

| ID | Scenario | Trigger | System Fallback Behavior | Audit / Alert |
| :--- | :--- | :--- | :--- | :--- |
| **EC-01** | AI Dosage / Clinical Hallucination | Drafted medication dosage conflicts with patient history or transcript | Flag low-confidence entity in red; block one-click sign-off until manually edited | Log hallucination flag for QA review |
| **EC-02** | Multi-Speaker Overlap | Family member or nurse speaks during doctor-patient exam | Label unrecognized voice as `Speaker_Unknown`; require clinician attribution before finalization | Record speaker edit delta |
| **EC-03** | EHR FHIR Write-Back Failure | Target EHR returns HTTP 503/504 after physician approves note | Store signed payload in encrypted retry queue with exponential backoff; retain local PDF export | Alert clinic IT admin & retry log |
