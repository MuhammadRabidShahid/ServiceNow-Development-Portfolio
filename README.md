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

### 03 — Assessment on-hold lifecycle controls

**Challenge:** Risk assessment workflows need a controlled way to pause active work without treating the assessment as completed or cancelled. Different assessment types may expose different lifecycle actions.

**Approach:** Implemented on-hold functionality across multiple assessment types, including configuration of a UI Action where needed. Investigated inconsistent behavior during acceptance testing and corrected the affected variants. The work reached readiness for user acceptance testing; final production deployment is not asserted here.

**Illustrative design:** Define eligible source states, expose the hold action only when appropriate, and validate the transition on the server rather than relying solely on button visibility. Preserve existing assessment data and evaluate how the hold state interacts with downstream workflow conditions.

**Skills:** UI Actions, lifecycle configuration, server-side validation, risk assessment workflows and cross-environment troubleshooting.

**Illustrative validation:** Exercise each supported assessment type, confirm ineligible states cannot transition to hold, verify ordinary edits do not change the lifecycle state, and check existing completion and cancellation paths for regressions.

### 04 — Workspace reporting and contextual filters

**Challenge:** A risk-management workspace needs reporting views that help users narrow results by business context rather than manually searching unrelated records.

**Approach:** Configured UI Builder filter conditions for multiple risk-management record categories and updated workspace reporting content. The changes passed the change approval process and were migrated to production.

**Illustrative design:** Connect filter inputs to compatible data resources using explicit field mappings. For example, a generic supplier filter can constrain a supplier list directly while a related assessment list uses its supplier reference. Keep the default unfiltered view meaningful, and ensure record access remains governed by platform ACLs independently of presentation filters.

**Skills:** UI Builder, workspace configuration, reference relationships, reporting, filter conditions and release management.

**Illustrative validation:** Select and clear each filter, check combined conditions and empty results, verify related-record mappings, and test with representative non-admin roles. Compare behavior across environments before release.
