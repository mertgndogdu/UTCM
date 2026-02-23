# Functional Specification: Unified Tenant Configuration Management (UTCM) Portal

## 1. Product Overview

The Unified Tenant Configuration Management (UTCM) Portal is an enterprise-grade, web-based administrative application designed to help Microsoft 365 and Azure administrators enforce and monitor tenant configuration compliance.

By leveraging the Microsoft Graph Unified Tenant Configuration Management (UTCM) beta APIs, the portal provides a centralized interface to:

- Capture tenant configuration snapshots
- Create and manage “golden” baselines
- Continuously monitor for configuration drift
- Support remediation workflows
- Track drift investigations and status
- Retain historical configuration evidence for compliance auditing

The portal acts as an abstraction layer over the raw Microsoft Graph UTCM beta APIs, providing usability improvements, quota protection, archival continuity, and collaborative issue tracking capabilities not available natively.

---

## 2. Goals and Scope

### 2.1 Goals
- Provide a secure administrative UI for UTCM snapshot, monitor, and drift workflows
- Enforce Microsoft Graph UTCM API constraints through UI and backend safeguards
- Enable long-term archival of configuration snapshots and drift evidence beyond native retention windows
- Improve operational response through drift visualization and remediation script generation
- Support team collaboration via issue tracking for drift events
- Support audit and compliance reporting use cases (PDF/CSV exports)

### 2.2 Out of Scope (Initial Version)
- Direct automatic remediation of tenant configurations (UTCM is read-only)
- Full change deployment/orchestration into Microsoft 365/Azure
- Non-Microsoft cloud configuration monitoring
- Native policy editing UI (portal generates scripts rather than directly editing configurations)

---

## 3. Technical Architecture and Tech Stack

### 3.1 Frontend and Full-Stack Framework
- Framework: Next.js (App Router)
- Rendering Model: React Server Components (RSC) for secure server-side data access
- Styling: Tailwind CSS
- UI Component Library: Microsoft Fluent UI React

The Next.js full-stack approach is used to keep Microsoft Graph tokens and privileged API calls on the server side, minimizing exposure to the browser and improving security.

### 3.2 Authentication
- Auth Framework: NextAuth.js (Auth.js)
- Identity Provider: Microsoft Entra ID (Azure Active Directory)
- Login Method: OAuth 2.0 authorization code flow for interactive users

### 3.3 Background Processing
- Option A: .NET 8 Worker Service (`IHostedService`)
- Option B: Azure Function (timer-triggered / queue-triggered)

Background processing is responsible for:
- Polling UTCM monitor results (6-hour cycles)
- Archiving completed snapshot payloads before native deletion
- Syncing drift records into local storage
- Processing large JSON payloads asynchronously
- Preparing report-ready datasets for compliance exports

### 3.4 Data and Storage
- Relational Database: Azure SQL Database
- ORM: Prisma or Drizzle ORM
- Blob Storage: Azure Blob Storage for long-term JSON payload archival

Azure SQL stores metadata (e.g., baseline records, monitor configurations, drift ticket state, comments, assignees, user preferences, report jobs).  
Blob Storage stores large JSON snapshots and historical drift payloads for long-term retention.

---

## 4. Security, Authentication, and Multi-Tenancy

### 4.1 Multi-Tenant Readiness (MSP Scenario)
The Entra ID application registration must be configured as Multi-Tenant to support MSP (Managed Service Provider) and multi-client administration models.

The Next.js backend dynamically selects the Microsoft Graph API client context using the authenticated user’s `tenantId` claim.

### 4.2 Role-Based Access Control (RBAC)
Access to the portal is restricted to users holding appropriate privileged roles, such as:
- Global Administrator
- Security Administrator

RBAC enforcement is performed via Next.js middleware and server-side session/token claim inspection.

### 4.3 Service Principal Execution for Backend Workers
Background workers do not rely on user sessions. They authenticate to Microsoft Graph using:
- Client Credentials flow
- x.509 certificate-based authentication
- Certificate stored in Azure Key Vault

This allows secure, unattended execution of archival, synchronization, and monitoring tasks.

### 4.4 Security Principles
- No Graph access tokens exposed to browser clients
- Server-side API proxying for privileged operations
- Secrets and certificates stored in Azure Key Vault
- Principle of least privilege applied to app permissions
- Audit logging for key administrative actions (baseline promotion, monitor creation, drift status changes, report exports)

---

## 5. Core Features and Graph UTCM API Constraints

The portal must function as a throttling shield and UX layer around the Microsoft Graph UTCM beta APIs, enforcing native API limitations before users trigger invalid or quota-risk operations.

### 5.1 Snapshot and Baseline Management (`configurationSnapshotJob`)

#### 5.1.1 Snapshot Job Limits and UI Enforcement
- Microsoft Graph UTCM limits tenants to 12 visible snapshot jobs
- The UI must prevent creation of new snapshot jobs if the limit is reached
- Users must delete older jobs before creating additional jobs

#### 5.1.2 Monthly Resource Data Limit
- UTCM enforces a hard limit of 20,000 resources per tenant per month
- The portal displays a dynamic monthly quota progress indicator
- Snapshot creation UI should warn or block users if creating a new snapshot risks exceeding the monthly quota

#### 5.1.3 Snapshot Retention and Archival Override
- Graph UTCM automatically deletes snapshot payloads after 7 days
- The portal’s background worker must fetch completed snapshots and archive their JSON payloads into Azure Blob Storage before expiration
- Azure SQL stores metadata references to archived blobs for retrieval and reporting

#### 5.1.4 Baseline Promotion
Users can review a completed snapshot payload and promote it to a named baseline (e.g., "Financial Sector Security Baseline v1").
Baseline records must include:
- Baseline name
- Source snapshot reference
- Tenant ID
- Created by
- Created date/time
- Resource count
- Optional notes/tags

---

### 5.2 Continuous Monitoring (`configurationMonitor`)

#### 5.2.1 Monitor Capacity
- A tenant may have up to 30 active monitors
- The UI must prevent creation of new monitors when the limit is reached

#### 5.2.2 Fixed Execution Interval
- UTCM monitors run on a fixed 6-hour interval (4 cycles per day)
- The UI must clearly communicate that the interval is API-enforced and not customizable

#### 5.2.3 Daily Resource Monitoring Quota
- UTCM caps monitoring at 800 resources per day
- The portal includes an interactive Quota Calculator in the monitor creation/edit flow

Quota Formula:
- `Resources in Baseline x 4 = Daily Quota Consumed`

The UI should:
- Show projected daily quota consumption in real time
- Warn when approaching limit
- Block save when projected usage exceeds tenant quota (unless a supported override policy exists)

#### 5.2.4 Monitor Result Synchronization
The background worker should periodically:
- Pull latest monitor results
- Detect new drifts
- Store drift metadata and references locally
- Trigger alert integrations (e.g., Microsoft Teams webhook) where configured

---

### 5.3 Drift Detection and Remediation (`configurationDrift`)

#### 5.3.1 Drift Center (Inbox Model)
The portal provides a centralized Drift Center with an inbox-style layout for reviewing and triaging detected drifts.

Each drift item includes:
- Tenant
- Monitor/baseline source
- Detection timestamp
- Severity (if available or inferred)
- Current issue status
- Assignee
- Summary of impacted configuration/resource

#### 5.3.2 Diff Viewer
A side-by-side JSON comparison view highlights divergence between:
- Expected baseline state
- Current drifted state

The diff viewer must support:
- Syntax highlighting
- Key-level change visualization
- Collapsible JSON nodes (optional but recommended)
- Copy-to-clipboard for values/snippets

#### 5.3.3 PowerShell Script Generation
UTCM is a read-only monitoring system, so the portal cannot directly remediate drift through UTCM APIs.

Instead, the portal dynamically generates a PowerShell remediation command (e.g., `Update-MgBetaIdentityConditionalAccessPolicy`) for admins to copy and execute manually in their administrative environment.

Script generation requirements:
- Command template based on detected resource type
- Insert expected baseline values where available
- Clear warning/disclaimer before execution
- Copy-to-clipboard interaction
- Optional export to `.ps1`

#### 5.3.4 Trackly-Style Issue Tracking for Drift Items
Drifts are treated as trackable entities with lightweight collaboration features:
- Assign to team member
- Status management (e.g., Open, Under Investigation, Resolved)
- Investigation notes/comments
- Optional links to change requests/tickets
- Timeline/history of actions

This issue-tracking layer is stored locally in Azure SQL and is independent of Graph UTCM native retention windows.

---

## 6. User Roles and Permissions (Functional)

### 6.1 Administrator Roles (Portal Usage)
- Global Admin / Security Admin: Full access to snapshots, baselines, monitors, drifts, compliance reporting
- Compliance Officer (optional app-level role): Read/reporting access, export permissions
- Security Engineer (optional app-level role): Drift review and issue-tracking actions, no baseline promotion (configurable)

### 6.2 App-Level Permission Controls (Optional Extension)
In addition to Entra role checks, the portal may implement app-specific permissions stored in Azure SQL for finer-grained control (e.g., view-only compliance users, drift triage-only users).

---

## 7. UI Architecture and Routing (Next.js App Router)

### 7.1 Global Dashboard Layout
Route: `app/dashboard/layout.tsx`

Contains:
- Persistent Fluent UI navigation sidebar:
  - Dashboard
  - Snapshots
  - Monitors
  - Drifts
  - Compliance
- Top header:
  - Authenticated Entra user profile
  - Active tenant switcher
  - Global status indicators (optional)

### 7.2 Dashboard Home
Route: `app/dashboard/page.tsx`

Purpose:
- Telemetry hub for key operational metrics

Widgets may include:
- API quota rings/donut charts (monthly snapshot quota, daily monitor quota)
- Active drifts inbox summary
- Baseline/monitor health overview
- Recent alerts or remediation activity

### 7.3 Snapshots Page
Route: `app/dashboard/snapshots/page.tsx`

Features:
- Data grid (up to 12 active snapshot jobs)
- Columns for creation date, status, resource count, Graph expiration timer
- Actions: view payload, archive status, delete job, promote to baseline
- Slide-out panel (`Panel`) for initiating new extraction jobs

### 7.4 Monitors Page
Route: `app/dashboard/monitors/page.tsx`

Features:
- List/grid of active monitors
- Monitor status and baseline association
- Display of fixed 6-hour cadence
- Create/edit monitor flow with QuotaCalculator React Client Component
- Quota validation before save

### 7.5 Drifts Page (Drift Center)
Route: `app/dashboard/drifts/page.tsx`

Features:
- Inbox-style drift list
- Side-by-side JSON diff viewer
- PowerShell remediation script generator
- Status dropdowns
- Assignee selectors
- Notes/comments panel
- Filtering (tenant, status, assignee, time range)

### 7.6 Compliance Page (Reporting Hub)
Route: `app/dashboard/compliance/page.tsx`

Features:
- Query interface for archived snapshots and drifts
- Time-range filters (e.g., last 30/90/180 days)
- Baseline compliance history views
- Export options:
  - PDF report
  - CSV extract

---

## 8. Reporting and Compliance Requirements

### 8.1 Native UTCM Retention Gaps
- Fixed drifts may be deleted natively after 30 days
- Snapshots are deleted natively after 7 days

The portal addresses this by using local archival and metadata persistence.

### 8.2 Reporting Hub Capabilities
The Reporting Hub must support:
- Historical baseline reference reporting
- Drift occurrence and remediation history
- Evidence retrieval from Blob Storage archive
- Quarter-based compliance reporting (e.g., 90-day audit window)
- PDF and CSV export generation

### 8.3 Export Outputs
- PDF: Human-readable executive/auditor report
- CSV: Raw data export for analysis

---

## 9. Non-Functional Requirements

### 9.1 Performance
- Server-side fetching for heavy Graph API responses
- Pagination and lazy loading for drift lists and reports
- Background processing for large JSON archival and sync operations

### 9.2 Reliability
- Retry policies for transient Graph API failures
- Idempotent archival jobs to avoid duplicate blob uploads
- Monitoring and alerting for failed sync/archive tasks

### 9.3 Security and Compliance
- Key Vault-managed secrets/certificates
- Audit logs for critical actions
- Least-privilege permissions
- TLS for all client-server and service-to-service communication

### 9.4 Usability
- Fluent UI-based UX aligned with Microsoft admin experiences
- Quota-aware warnings and validations
- Clear messaging for API-enforced constraints (limits, intervals, expirations)

---

## 10. Assumptions and Dependencies

### 10.1 Assumptions
- Microsoft Graph UTCM beta APIs remain available and sufficiently stable for the target use cases
- Tenant admins grant the necessary Graph permissions
- Azure services (SQL, Blob, Key Vault, Functions/Worker hosting) are available in target environments

### 10.2 External Dependencies
- Microsoft Graph UTCM beta endpoints
- Microsoft Entra ID / Azure AD authentication
- Azure SQL Database
- Azure Blob Storage
- Azure Key Vault
- Optional Microsoft Teams webhook integration for alerts

---

## 11. Future Enhancements (Optional Roadmap)

- Advanced drift severity scoring and prioritization
- Approval workflows before marking drift as resolved
- Tenant-wide dashboard aggregation for MSP operations
- Change-ticket system integrations (e.g., ServiceNow, Jira)
- Enhanced remediation playbook generation
- Scheduled compliance report delivery

---

## 12. Related Documentation

For detailed information on the database schema and data model, including:
- Entity relationships and Prisma/Drizzle schema definitions
- Indexing strategies and query optimization
- Blob storage integration patterns
- Multi-tenancy and security considerations

Please refer to: [Database_Schema_UTCM.md](Database_Schema_UTCM.md)