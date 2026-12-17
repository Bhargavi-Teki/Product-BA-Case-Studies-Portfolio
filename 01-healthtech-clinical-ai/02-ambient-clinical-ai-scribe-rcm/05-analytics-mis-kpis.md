# Analytics, SLAs & MIS KPIs

## North Star & Operational Metrics
* **North Star Metric:** Average Consultation-End-to-Signed-SOAP-Note Turnaround Time (Target: < 3 minutes).
* **Guardrail Metric:** Clinician Edit Rate on AI-Suggested ICD-10/HCC & CPT/E&M Codes (Target: < 12% override rate).
* **RCM KPI:** First-Pass Clean Claim Submission Rate (Target: ≥ 93%).

## Telemetry Event Schema
* `ambient_session_stopped` (`provider_id`, `encounter_id`, `duration_sec`, `speaker_count`)
* `voice_command_executed` (`encounter_id`, `target_soap_section`, `parse_success_bool`)
* `billing_codes_signed` (`encounter_id`, `icd10_accepted_count`, `cpt_override_count`)
