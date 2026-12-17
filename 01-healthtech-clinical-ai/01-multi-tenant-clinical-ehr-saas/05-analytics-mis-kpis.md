# Analytics, SLAs & MIS KPIs

## North Star & Operational Metrics
* **North Star Metric:** Average Encounter-to-Signed-Note Turnaround Time (Target: < 3 minutes).
* **Guardrail Metric:** AI-Generated SOAP Note Clinician Edit Rate (Target: < 15% character delta).
* **RCM KPI:** First-Pass Insurance Claim Acceptance Rate (Target: ≥ 92%).

## Telemetry Event Schema
* `clinical_session_started` (`facility_id`, `provider_id`, `encounter_type`)
* `soap_note_signed` (`encounter_id`, `ai_edit_distance_pct`, `icd10_codes_accepted`)
* `fhir_writeback_failed` (`facility_id`, `ehr_vendor`, `http_status_code`)

