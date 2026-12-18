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

### 05 — Document automation and cross-environment add-in troubleshooting

**Challenge:** Business users need reusable document templates, but an authoring add-in that works in one environment may fail in another because deployment and authentication settings differ.

**Approach:** Worked with ServiceNow Document Designer and Microsoft 365 add-in deployment. Created an environment-specific manifest and coordinated its upload through the Microsoft 365 administration process. Verified functionality in development and investigated HTTP response and single sign-on failures in acceptance testing. The acceptance environment issue was subsequently resolved with assistance from the Microsoft 365 administrator.

**Illustrative design:** Maintain environment-specific manifest configuration, validate the service endpoint and authentication prerequisites, and separate document template configuration from add-in deployment. Use synthetic records to verify that template fields resolve correctly without exposing business data.

**Skills:** Document Designer, Microsoft 365 add-in configuration, document templates, authentication troubleshooting and cross-team coordination.

**Illustrative validation:** Confirm the add-in loads for an authorized test user, opens the intended environment, retrieves permitted template data and generates a document with expected field values. Check authentication failures separately from template rendering failures.

### 06 — Update set dependency and batch deployment troubleshooting

**Challenge:** A batch deployment can appear complete even when dependent child update sets have not been committed, leaving acceptance testing with incomplete configuration.

**Approach:** Investigated an acceptance-testing failure associated with missing child update set commits during a batch migration. Identified the incomplete deployment and coordinated manual commits of the required update sets. This work involved checking deployment state rather than assuming that a failed functional test necessarily indicated a defect in the original implementation.

**Illustrative design:** Before promotion, inventory the parent and child update sets, check preview results and dependencies, and review conflicts against the target environment. After committing, reconcile the expected configuration inventory with the actual committed sets. Treat conflict resolution and any backout decision as controlled release activities.

**Skills:** Update Sets, batch migration, dependency analysis, preview and commit troubleshooting, acceptance testing and release coordination.

**Illustrative validation:** In a non-production environment, verify all expected child sets are committed, inspect the affected configuration records, rerun the original failing scenario and document any remaining discrepancies before requesting sign-off.


### 07 — Reassessment date protection after closure

**Challenge:** A completed risk assessment should retain its established reassessment schedule when users subsequently add comments or work notes. An intentional date override is a separate business operation and must remain available where authorized.

**Approach:** Investigated the reported date recalculation defect by reviewing assessment Business Rules, testing ordinary record updates, and examining the existing date override behavior. Observed that adding a work note did not reproduce the date change in the tested development scenario. Reviewed possible rule changes and reverted exploratory changes while narrowing the problem. Development completion was reported, but the final implementation and acceptance outcome are not independently established here.

**Illustrative design:** Trace every writer of the scheduling field, including asynchronous automation and related-record updates. Restrict automatic recalculation to the relevant lifecycle transition or genuine scheduling-input change, rather than every update to a closed record. Preserve the existing authorized override path and its justification requirements. Avoid disabling unrelated workflows as a blanket workaround.

**Skills:** Business Rule analysis, journal fields, change detection, lifecycle conditions, defect reproduction and regression testing.

**Illustrative validation:** Close a synthetic assessment and record its scheduled date. Add a comment and a work note in separate transactions, then verify the date remains stable after asynchronous processing. Test an authorized override, a legitimate closure transition and unrelated field updates independently.

### 08 — Out-of-box configuration alignment and migration

**Challenge:** Long-lived platform customizations can complicate adoption of standard capabilities. Moving toward out-of-box behavior requires distinguishing intentional business extensions from obsolete or conflicting configuration.

**Approach:** Worked on migrating configuration from a laboratory environment into development, reviewing skipped records and addressing migration issues, including plugin repair. Prepared documentation describing configuration restored toward the standard baseline and customizations retained. This describes development-stage migration and investigation, not a claim of completed production rollout.

**Illustrative design:** Inventory affected configuration records and dependencies, compare the target version with the standard baseline, and classify differences as retain, revert or reconcile. Review each skipped record before deciding whether to accept the incoming version or preserve a justified local change. Record the rationale and validate dependent workflows before promoting the changes.

**Skills:** Platform configuration, out-of-box alignment, update set preview, skipped-record analysis, plugin troubleshooting and technical documentation.

**Illustrative validation:** Verify required plugins and dependencies in a non-production environment, compare selected configuration against the intended baseline, exercise both standard workflows and retained extensions, and document unresolved conflicts before release approval.

### 09 — Related-list visibility and access control troubleshooting

**Challenge:** Users need to inspect questionnaire relationships from a control objective, but a related list that is visible in development may be absent in acceptance testing.

**Approach:** Investigated the missing questionnaire-related list on control objective records and compared behavior across environments. The acceptance-testing issue was identified as an access-control discrepancy and resolved by a team member. The contribution described here is investigation and coordination, not authorship of the final ACL change.

**Illustrative design:** First establish whether the relationship is configured and whether matching records exist. Then distinguish form or workspace presentation from record and field authorization. Compare the effective permissions of a representative authorized user across environments, including permissions on the relationship and referenced records. Apply only the minimum access required; do not grant broad administrative privileges to restore visibility.

**Skills:** ACL troubleshooting, related lists, reference relationships, role-based access, environment comparison and acceptance testing.

**Illustrative validation:** Use synthetic control and questionnaire records. Confirm that an authorized user can view the intended relationships, an unauthorized user cannot retrieve restricted data through either the interface or direct record access, and existing permissions remain intact.

### 10 — Risk scoring investigation during standard capability adoption

**Challenge:** A risk-management implementation can display an unexpected default risk rating or fail to propagate a calculated rating from an underlying risk component to its parent record.

**Approach:** Participated in investigating standard element risk scoring and parent risk rating updates. Reviewed the scoring configuration and identified a customized scoring Script Include as a candidate for further analysis, without establishing that it caused the defect. Collaborated with the team during troubleshooting and subsequent vendor-assisted remediation. Testing was still in progress in the last recorded update; final resolution and production deployment are not asserted.

**Illustrative design:** Trace the calculation and aggregation paths separately. With synthetic inputs, verify the component score, applicable rating thresholds, triggering conditions and parent aggregation. Compare customized scoring logic against the applicable standard baseline in a controlled environment. Distinguish a missing recalculation trigger from a calculation that runs but produces an incorrect result. Avoid reverting custom logic without reviewing its dependencies and intended behavior.

**Skills:** Script Include analysis, risk scoring, configuration comparison, root-cause investigation, standard platform functionality and technical collaboration.

**Illustrative validation:** Create synthetic parent and component records with known scoring inputs. Exercise initial calculation, changes to component inputs and subsequent parent aggregation. Check expected ratings against the configured thresholds and allow asynchronous processing to finish before evaluating the result. Record discrepancies and repeat the scenarios after any approved remediation.


### 11 — Demand intake and approval automation

**Challenge:** Portfolio teams need a consistent way to capture proposed work and route it for review without relying on informal requests or manually tracking approval decisions.

**Approach:** Built demand intake and approval workflows in ServiceNow Strategic Portfolio Management using Record Producers, Flow Designer and custom business logic. Also worked on portfolio reporting and dashboards. This describes implementation experience; no quantified efficiency improvement or specific production rollout is asserted.

**Illustrative design:** Use a Record Producer to capture a synthetic demand's business objective, expected benefit and requested delivery window. Map inputs to the demand record, validate mandatory information on the server, and trigger a flow to route the request to the appropriate reviewer. Keep approval decisions separate from demand prioritization and restrict access according to the user's role.

**Skills:** SPM, Record Producers, Flow Designer, approval workflows, server-side validation and portfolio reporting.

**Illustrative validation:** Submit complete and incomplete requests, exercise approval and rejection paths, verify the resulting demand state and check that repeated edits do not create duplicate approvals. Confirm that reporting reflects the intended records and respects access permissions.

### 12 — Discovery and CMDB data quality

**Challenge:** Infrastructure discovery can produce incomplete, duplicated or incorrectly classified configuration items, reducing confidence in the CMDB and its relationships.

**Approach:** Supported ServiceNow Discovery and Service Mapping by troubleshooting schedules, patterns and MID Servers, and worked on resolving duplicate or misclassified configuration items. Also supported CI reconciliation, relationships and alignment with the Common Service Data Model. This summarizes hands-on support experience rather than claiming ownership of an entire discovery implementation or measured improvements.

**Illustrative design:** For a synthetic server, inspect the discovery execution status and MID Server connectivity, then review identification and classification results before investigating pattern behavior. Compare incoming identifiers with existing CI records and examine Identification and Reconciliation Engine rules before attempting any duplicate remediation. Review relationships and dependent services before merging or retiring records through an approved process.

**Skills:** ITOM Discovery, Service Mapping, MID Server troubleshooting, CMDB, CI identification and reconciliation, CSDM and data quality.

**Illustrative validation:** In a controlled environment, discover the same synthetic host twice and verify that the intended CI is updated rather than duplicated. Check classification, key attributes and relationships; exercise a failed discovery scenario and confirm that the failure is diagnosable without exposing credentials or infrastructure details.


### 13 — Conversational self-service with Virtual Agent

**Challenge:** Routine service requests and information lookups can require users to navigate multiple forms or contact a support team.

**Approach:** Created ServiceNow Virtual Agent topics connected to backend workflows for service requests and information retrieval. This describes topic configuration and workflow integration experience, not a claim of measured deflection or autonomous AI capabilities.

**Illustrative design:** Build a generic service request topic that collects the minimum necessary inputs, validates them, invokes an authorized backend flow and returns a meaningful confirmation. Provide a fallback for unsupported requests and avoid exposing restricted record information through conversational responses.

**Skills:** Virtual Agent, conversational topic design, Flow Designer, service catalog and workflow integration.

**Illustrative validation:** Exercise a successful request, missing inputs, an unauthorized lookup and a backend failure using synthetic records. Confirm the conversation reports the actual outcome and does not create duplicate requests on retry.

### 14 — Mobile field service workflow enhancements

**Challenge:** Field technicians need practical mobile workflows to access work orders and capture asset information without unnecessary manual navigation.

**Approach:** Enhanced field service mobile workflows for work orders, asset tracking and scanning using platform scripts, ACLs and Flow Designer. This summarizes implementation experience without claiming ownership of an entire mobile rollout or quantified operational improvements.

**Illustrative design:** Configure a generic technician workflow that displays assigned work, accepts a scanned asset identifier, validates the corresponding record and routes the permitted update through server-side logic. Keep access restrictions independent of mobile screen visibility and provide a clear response when an identifier cannot be matched.

**Skills:** Field Service Management, mobile workflow configuration, asset tracking, scanning, ACLs and Flow Designer.

**Illustrative validation:** Use synthetic work orders and assets to test valid and invalid scans, unauthorized record access, repeated submissions and expected workflow updates. Verify that a failed lookup does not modify an unrelated asset.


### 15 — Directory and endpoint inventory data integration

**Challenge:** External directory and endpoint inventory sources need to be incorporated into ServiceNow without creating inconsistent records or overwriting authoritative data.

**Approach:** Integrated LDAP/Active Directory and SCCM/MECM data using imports and transformations, and supported CI reconciliation and relationships. This describes hands-on integration experience, not ownership of the external systems or a quantified data-quality improvement.

**Illustrative design:** Stage incoming records in an import set, map source attributes to the appropriate target fields, and validate identifiers before processing. For directory records, select a stable matching key and handle missing values explicitly. For configuration items, use an appropriate identification and reconciliation path rather than assuming a generic transform-map coalesce rule is sufficient. Keep credentials outside scripts and review source precedence before allowing updates.

**Skills:** LDAP, Active Directory, SCCM/MECM, Import Sets, Transform Maps, data mapping and CMDB reconciliation.

**Illustrative validation:** Import synthetic directory and inventory records twice, verify that matching records are updated rather than duplicated, check malformed input handling and confirm that an unauthorized source cannot overwrite protected attributes.

### 16 — ITSM service lifecycle configuration

**Challenge:** Service desk teams need consistent incident, problem, change and request processes, including routing, service commitments and notifications.

**Approach:** Configured ITSM processes, catalog items, assignment rules, SLAs and notifications using platform scripting and automation. This summarizes configuration experience across service management processes without asserting a specific deployment outcome or measured service improvement.

**Illustrative design:** Route a synthetic incident using category and service context, associate recurring incidents with a problem where appropriate, and manage proposed remediation through the applicable change process. Define SLA start, pause and stop conditions against the relevant task lifecycle. Keep request fulfillment distinct from incident restoration and configure notifications around meaningful events rather than every record update.

**Skills:** Incident Management, Problem Management, Change Management, Request Management, Service Catalog, assignment rules, SLA configuration and notifications.

**Illustrative validation:** Test routing with complete and incomplete inputs, verify SLA behavior through eligible state transitions, exercise a sample request fulfillment path and confirm notifications reach only intended recipients. Check that unrelated edits do not generate repeated notifications.


### 17 — Microsoft Teams collaboration for service operations

**Challenge:** Service desk collaboration and approval decisions can become fragmented when communication occurs outside the service management interface.

**Approach:** Worked with ServiceNow and Microsoft Teams integration capabilities involving initiating Teams conversations from incidents, approvals through Teams and recording caller chat in the service context. This describes the functionality worked on, without asserting ownership of the complete integration or a confirmed production rollout.

**Illustrative design:** Provide an authorized incident user with a contextual collaboration action. Associate the conversation with the appropriate service record and keep approval decisions synchronized with the authoritative approval record. Define which conversation information may be retained, subject to organizational privacy and retention policies. Treat messaging failures separately from incident state changes.

**Skills:** ITSM collaboration, Microsoft Teams integration, approval workflows, record context and integration troubleshooting.

**Illustrative validation:** Use a synthetic incident and test identities to check conversation initiation, authorized approval and rejection, repeated responses and unavailable messaging services. Verify that unauthorized users cannot act on approvals and that conversation information is not associated with unrelated records.

### 18 — Customer service case workflow configuration

**Challenge:** Customer-facing support needs a consistent case lifecycle that distinguishes customer communication and case ownership from internal technical incident handling.

**Approach:** Configured ServiceNow Customer Service Management processes and case workflows as part of broader service management configuration experience. This describes the documented area of hands-on work; the specific routing and validation design below is illustrative, not a claim of an implemented customer deployment.

**Illustrative design:** Capture a synthetic customer inquiry as a case, validate the relevant customer relationship and route it to an appropriate support queue. Keep customer-visible communication separate from internal investigation notes. Where technical restoration is needed, associate an internal incident with the case while preserving independent lifecycle and access requirements. Define closure criteria and notification events explicitly.

**Skills:** Customer Service Management, case workflows, assignment logic, notifications, reference relationships and access-aware configuration.

**Illustrative validation:** Exercise case creation, reassignment, customer communication, escalation to internal support and closure with synthetic records. Check that users cannot access another customer's restricted cases, internal notes remain protected and repeated updates do not trigger unnecessary notifications.


### 19 — Maximum inherent risk aggregation across linked elements

**Challenge:** An engagement linked to multiple risk elements needs an inherent risk rating derived from the highest applicable element rating, rather than an arbitrary related record.

**Approach:** Implemented and tested a server-side solution using two Business Rules and a Script Include after exploring alternative automation approaches. Investigated the distinction between rating and tier values and traced a mapping lookup that initially returned no records. Successful testing was reported in development; production deployment is not asserted.

**Illustrative design:** Centralize aggregation in a reusable server-side function. Resolve the linked elements, translate their ratings into an explicitly configured ordinal ranking, and select the maximum valid rank. Invoke recalculation from relevant relationship or scoring changes. Define the empty-set behavior with the business owner and avoid comparing display labels alphabetically.

**Skills:** Business Rules, Script Includes, many-to-many relationships, rating mapping, server-side debugging and regression testing.

**Illustrative validation:** Link synthetic elements with different ratings, change the highest rating, remove a relationship and test an unmapped value. Verify that the intended parent is recalculated and unrelated engagements are unchanged. These are proposed regression scenarios, not a record of executed tests.

### 20 — Engagement contact selection and relationship configuration

**Challenge:** Risk assessment users need to distinguish contacts associated with a third party from contacts relevant to a particular engagement, so that assessments can be directed to the intended person.

**Approach:** Reviewed standard third-party and engagement contact capabilities against requirements for contact grouping and assessment assignment. Identified existing contact relationships as relevant to the requirements and worked on an engagement contact field change. Acceptance testing encountered a deployment dependency issue; final production availability is not asserted.

**Illustrative design:** Model the organization-to-contact and engagement-to-contact relationships separately. Constrain a contact selector to eligible contacts associated with the relevant business context and validate the selection on the server. Do not assume that selecting a contact automatically grants access to assessment records or authorizes external communication.

**Skills:** TPRM configuration, reference fields, relationship modeling, requirements analysis and acceptance testing.

**Illustrative validation:** Create two synthetic organizations and engagements with distinct contacts. Verify that eligible contacts can be selected, unrelated contacts are excluded, and a changed engagement does not silently retain an invalid contact. Check authorization separately from reference filtering.
