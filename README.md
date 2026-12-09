# ServiceNow-Development-Portfolio
A professional portfolio showcasing ServiceNow development, enterprise automation, integrations, and real-world implementation case studies.

## Portfolio case studies

These summaries describe anonymized implementation experience. All examples are independently written and illustrative; no proprietary scripts, client details or internal identifiers are included.

### 01 — Integration failure monitoring

**Challenge:** Failed integration flows can be difficult for support teams to identify promptly.

**Approach:** Worked on incident-based flow failure monitoring with configurable routing and a dedicated reporting dashboard. The generalized workflow detects failed executions, filters relevant integration types, creates an incident with a sanitized error summary, and surfaces incidents through reporting.

**Skills:** Business Rules, Flow Designer, ITSM, reporting and operational monitoring.

**Illustrative validation:** Confirm relevant failures create incidents, unrelated failures are excluded, and error summaries do not expose sensitive payloads.

### 02 — Risk assessment lifecycle automation

**Challenge:** Related questionnaires may remain active after a parent risk assessment is cancelled.

**Approach:** Worked on automation to synchronize questionnaire cancellation with the parent assessment. The generalized design checks for a cancellation transition, identifies linked questionnaire records and applies appropriate state changes.

**Skills:** Business Rules, related-record queries, state management, risk workflows and regression testing.

**Illustrative validation:** Confirm cancellation updates only intended records, ordinary edits do not trigger cancellation, and unrelated records remain unchanged.
