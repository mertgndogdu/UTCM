User Journeys
Unified Tenant Configuration Management (UTCM) Portal

This document describes key user journeys for the UTCM Portal based on expected administrator and compliance workflows.

---

Journey 1: Establishing a Golden Baseline for a Regulated Client

 Persona
- Microsoft 365 / Azure Administrator
- Responsible for tenant hardening and policy standardization

 Scenario
The admin has completed configuration of strict Conditional Access and Intune device compliance policies for a US startup in the financial sector and needs to preserve this state as the definitive standard.

 Goal
Create a trusted “golden baseline” from a validated tenant configuration snapshot.

 Preconditions
- Admin is authenticated via Entra ID
- Admin has required RBAC permissions (Global Administrator or Security Administrator)
- Tenant is selected in the portal
- Snapshot quota and snapshot job slot availability are within allowed limits

 Trigger
The admin decides to formalize the current compliant configuration as a reusable baseline.

 Main Flow
1. Admin navigates to Dashboard > Snapshots.
2. Admin reviews current snapshot job list and confirms available job capacity (max 12 visible jobs).
3. Admin clicks New Snapshot Extraction from the slide-out panel.
4. Portal validates:
   - Snapshot job capacity
   - Monthly resource quota (20,000 resources/month)
5. Portal submits snapshot job request to Microsoft Graph UTCM.
6. Snapshot job appears in the data grid with status (e.g., Pending / Running).
7. Admin returns later or refreshes the page until the job shows Completed.
8. Admin opens the snapshot payload review panel.
9. Admin verifies that required financial compliance policies and resources are included.
10. Admin clicks Promote to Baseline.
11. Admin enters a baseline name (e.g., Financial Sector Security Baseline v1) and optional notes/tags.
12. Portal stores baseline metadata in Azure SQL and links to archived/active snapshot payload reference.

 System Response
- Snapshot job is created and tracked
- Monthly quota usage is updated in UI
- Baseline record is created and available for monitor attachment

 Constraints / Edge Cases
- If 12 snapshot jobs already exist, portal blocks creation and prompts deletion of older jobs
- If projected monthly resource usage exceeds quota, portal warns or blocks action
- If Graph snapshot expires before archival, portal should display archival failure state (if applicable)

 Success Outcome
A validated, named baseline is created and available for future monitoring and reporting.

---

 Journey 2: Configuring Monitors and Managing API Quotas

 Persona
- Microsoft 365 / Azure Administrator
- Responsible for continuous compliance monitoring

 Scenario
The admin needs to continuously monitor the financial baseline while staying within the UTCM daily monitoring quota.

 Goal
Create a monitor for a selected baseline without exceeding the 800-resource daily limit.

 Preconditions
- Baseline already exists
- Admin has monitor management permissions
- Tenant has available monitor capacity (max 30 active monitors)

 Trigger
The admin wants to enable ongoing drift detection for a baseline.

 Main Flow
1. Admin navigates to Dashboard > Monitors.
2. Admin clicks Create Monitor.
3. Admin selects the baseline: Financial Sector Security Baseline v1.
4. Portal loads resource count from the selected baseline.
5. The Quota Calculator client component displays projected usage using formula:
   - `Resources in Baseline x 4 = Daily Quota Consumed`
6. Admin reviews the calculation (example: `50 x 4 = 200` daily resources).
7. Portal displays remaining daily quota (e.g., 600 of 800 remaining).
8. Admin confirms monitor settings.
9. Portal validates:
   - Active monitor count < 30
   - Projected daily quota <= 800
10. Admin clicks Save Monitor.
11. Portal creates the monitor and displays it in the active monitor list with fixed 6-hour interval messaging.

 System Response
- Monitor is created and associated with the selected baseline
- Daily quota indicators update
- UI explicitly shows UTCM’s API-enforced 6-hour execution interval

 Constraints / Edge Cases
- If monitor limit (30) is reached, portal blocks creation
- If quota would exceed 800/day, portal blocks save and suggests reducing monitored scope (if supported)
- Interval is not user-configurable and must be shown as fixed

 Success Outcome
A valid monitor is created and scheduled for UTCM’s automatic 6-hour execution cycle.

---

 Journey 3: Remediating Configuration Drift via Script Generation

 Persona
- Security Administrator / Tenant Administrator
- Responsible for responding to configuration drift alerts

 Scenario
A helpdesk technician temporarily disables a required MFA policy for troubleshooting and forgets to re-enable it.

 Goal
Identify the drift, review the exact difference, and restore the expected configuration using a generated PowerShell command.

 Preconditions
- A monitor is active for the relevant baseline
- UTCM monitor cycle has run and detected drift
- Drift data has been synchronized into the portal
- Admin has permissions to view drifts and remediate externally

 Trigger
The 6-hour UTCM monitor cycle detects a drift and a Teams webhook alerts the admin.

 Main Flow
1. Admin receives a Microsoft Teams alert indicating a configuration drift.
2. Admin clicks the alert link to open the UTCM Portal Drift Center.
3. Portal displays the new drift item in the inbox list.
4. Admin selects the drift item.
5. Portal opens the side-by-side JSON Diff Viewer:
   - Expected baseline state
   - Current drifted state
6. Admin reviews the exact divergence (e.g., MFA policy disabled state).
7. Portal generates a remediation PowerShell command/snippet (e.g., based on `Update-MgBetaIdentityConditionalAccessPolicy`).
8. Admin clicks Copy Script.
9. Admin runs the command in an approved administrative PowerShell environment.
10. Admin returns to the portal and updates the drift item status (e.g., Resolved), optionally adding a note.

 System Response
- Diff is clearly visualized
- Script is generated based on the drifted resource type and expected baseline values
- Drift issue status and notes are persisted locally

 Constraints / Edge Cases
- UTCM is read-only; the portal cannot directly apply remediation
- Generated script may require manual review and credentials/permissions in the admin environment
- If script template is unavailable for a resource type, portal should provide guidance and raw diff details

 Success Outcome
The admin restores the intended configuration and records remediation status in the Drift Center.

---

 Journey 4: Collaborative Issue Tracking for Complex Drift Investigation

 Persona
- Lead Administrator
- Security Engineer (assignee)
- Team members collaborating on investigation

 Scenario
A complex drift impacts multiple Entra ID workloads and requires investigation before remediation.

 Goal
Use the built-in trackable drift issue workflow to coordinate team investigation and resolution.

 Preconditions
- Drift has been detected and synchronized into the portal
- Team members can access the portal and are identifiable for assignment
- Issue tracking features are enabled (status, assignee, comments)

 Trigger
The lead admin determines the drift is too complex for immediate reversion and needs team investigation.

 Main Flow
1. Lead admin opens Dashboard > Drifts and selects the relevant drift item.
2. Lead admin reviews diff details and determines further investigation is required.
3. Lead admin changes drift status from Open to Under Investigation.
4. Lead admin assigns the drift to a security engineer.
5. Lead admin adds an investigation note with context (e.g., link/reference to a change-control ticket).
6. Assignee opens the drift item and reviews the diff and history.
7. Assignee adds findings as comments/notes.
8. Team members collaborate asynchronously through the drift issue thread.
9. Once root cause is identified and correction is applied, assignee or lead admin updates status to Resolved.
10. Final notes are added to document cause, remediation action, and resolution timestamp.

 System Response
- Drift issue state changes are stored in Azure SQL
- Assignment and notes are visible in the drift timeline/history
- Portal retains collaboration metadata even if native Graph retention windows expire

 Constraints / Edge Cases
- Assignee list depends on available portal users / directory sync strategy
- Multiple related drifts may require cross-linking (future enhancement)
- Permission model may restrict who can reassign or resolve items

 Success Outcome
The team investigates and documents a complex drift using a structured workflow, preserving operational and audit context.

---

 Journey 5: Compliance Auditing and Historical Reporting (90-Day Request)

 Persona
- Compliance Officer / Auditor-facing Administrator

 Scenario
An external auditor requests evidence that the tenant’s security configurations remained compliant over the last 90 days.

 Goal
Generate a consolidated historical report using locally archived snapshots and drift/remediation records, despite UTCM native retention limits.

 Preconditions
- Background worker archival is functioning
- Snapshot and drift data have been archived in Blob Storage / metadata stored in Azure SQL
- User has access to the Reporting Hub and export permissions

 Trigger
An auditor requests a 90-day compliance evidence report.

 Main Flow
1. Compliance Officer navigates to Dashboard > Compliance (Reporting Hub).
2. Officer selects a 90-day date range (e.g., last quarter).
3. Officer filters by tenant and relevant baseline(s).
4. Portal queries Azure SQL for:
   - Baseline history metadata
   - Drift records and statuses
   - Remediation timestamps and notes
   - References to archived JSON payloads in Blob Storage
5. Portal retrieves and compiles the report dataset.
6. Officer previews a summary of:
   - Baselines in effect
   - Drift events detected
   - Remediation outcomes
   - Outstanding issues (if any)
7. Officer selects export format:
   - PDF for audit submission
   - CSV for supporting analysis
8. Portal generates the export and provides download links/files.
9. Officer shares the report with the auditor.

 System Response
- Historical data is available beyond native UTCM retention windows (7-day snapshots / 30-day fixed drifts)
- Report output is generated from locally archived evidence sources
- Exports are logged as an auditable action (recommended)

 Constraints / Edge Cases
- Missing archival data should be flagged transparently in the report
- Large date ranges may require asynchronous generation or queued jobs (implementation-dependent)
- Blob retrieval failures should produce partial-report warnings rather than silent failures

 Success Outcome
The officer provides a credible, consolidated 90-day compliance report backed by archived UTCM evidence and local issue-tracking records.

---

 Summary of Key UX Principles Across Journeys

- Quota-aware UX: Users are guided and protected from Graph API limits before submission
- Constraint transparency: Fixed intervals, retention windows, and caps are clearly communicated
- Operational efficiency: Drift diffing and script generation reduce remediation time
- Audit readiness: Local archival overcomes native UTCM retention limitations
- Collaboration-first drift handling: Drifts are manageable as tracked issues, not just raw alerts