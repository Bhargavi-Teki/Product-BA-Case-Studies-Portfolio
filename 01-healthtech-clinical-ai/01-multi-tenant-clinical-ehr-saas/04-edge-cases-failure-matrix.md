# Edge Cases & Failure-Mode Matrix

| ID | Scenario | Trigger | System Fallback Behavior | Audit / Alert |
| :--- | :--- | :--- | :--- | :--- |
| **EC-01** | FHIR Write-Back Timeout | External EHR API returns HTTP 504 after note sign-off | Queue signed note in encrypted retry buffer (exponential backoff) | Flag facility sync log & alert IT Admin |
| **EC-02** | Payer Eligibility Pending | Insurance API times out during admission | Allow provisional intake with `PENDING_VERIFICATION` badge; block automated claim submission | Notify billing clerk |
| **EC-03** | Multi-Speaker Audio Overlap | Family member speaks during ambient session | Highlight low-confidence transcript segments in amber; require mandatory clinician confirmation | Log edit delta |

