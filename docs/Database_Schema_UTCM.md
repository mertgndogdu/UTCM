# Database Schema and Data Model
## Unified Tenant Configuration Management (UTCM) Portal

This document outlines the relational database schema for Azure SQL Database, designed to support issue-tracking, archival metadata, user preferences, and compliance reporting requirements.

---

## 1. Core Entities

### **Tenants**
Stores information about managed Microsoft 365 tenants.

```typescript
model Tenant {
  id            String   @id @default(cuid())
  tenantId      String   @unique // Microsoft Entra tenant ID
  displayName   String
  domain        String?
  isActive      Boolean  @default(true)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  
  // Relations
  snapshots     Snapshot[]
  baselines     Baseline[]
  monitors      Monitor[]
  drifts        Drift[]
  quotaTracking QuotaTracking[]
}
```

### **Snapshots**
Metadata for UTCM snapshot jobs and archived payloads.

```typescript
model Snapshot {
  id                    String    @id @default(cuid())
  tenantId              String
  graphSnapshotId       String?   // Microsoft Graph snapshot job ID
  status                String    // Pending, Running, Completed, Failed, Archived
  resourceCount         Int?
  createdAt             DateTime  @default(now())
  completedAt           DateTime?
  graphExpiresAt        DateTime? // 7-day native retention
  
  // Archival references
  isArchived            Boolean   @default(false)
  blobStorageUrl        String?   // Azure Blob Storage URL for JSON payload
  archivalCompletedAt   DateTime?
  
  // Audit
  createdBy             String    // User UPN or ID
  
  // Relations
  tenant                Tenant    @relation(fields: [tenantId], references: [id])
  baselines             Baseline[]
  
  @@index([tenantId, status])
  @@index([graphExpiresAt])
}
```

### **Baselines**
Golden configuration baselines promoted from snapshots.

```typescript
model Baseline {
  id                String   @id @default(cuid())
  tenantId          String
  snapshotId        String
  name              String
  description       String?
  resourceCount     Int
  tags              String?  // JSON array of tags
  isActive          Boolean  @default(true)
  createdAt         DateTime @default(now())
  createdBy         String   // User UPN or ID
  updatedAt         DateTime @updatedAt
  
  // Relations
  tenant            Tenant   @relation(fields: [tenantId], references: [id])
  snapshot          Snapshot @relation(fields: [snapshotId], references: [id])
  monitors          Monitor[]
  drifts            Drift[]
  
  @@index([tenantId, isActive])
  @@index([name])
}
```

### **Monitors**
Continuous monitoring configurations.

```typescript
model Monitor {
  id                    String   @id @default(cuid())
  tenantId              String
  baselineId            String
  graphMonitorId        String?  // Microsoft Graph monitor ID
  name                  String
  description           String?
  isActive              Boolean  @default(true)
  
  // Quota tracking
  resourceCount         Int      // Resources being monitored
  dailyQuotaConsumption Int      // resourceCount x 4
  
  // Metadata
  createdAt             DateTime @default(now())
  createdBy             String
  updatedAt             DateTime @updatedAt
  lastSyncAt            DateTime?
  
  // Relations
  tenant                Tenant   @relation(fields: [tenantId], references: [id])
  baseline              Baseline @relation(fields: [baselineId], references: [id])
  drifts                Drift[]
  
  @@index([tenantId, isActive])
  @@index([baselineId])
}
```

### **Drifts**
Detected configuration drift events with issue-tracking capabilities.

```typescript
model Drift {
  id                  String    @id @default(cuid())
  tenantId            String
  monitorId           String
  baselineId          String
  graphDriftId        String?   // Microsoft Graph drift ID
  
  // Drift details
  resourceType        String    // e.g., ConditionalAccessPolicy, IntunePolicy
  resourceId          String
  resourceName        String?
  severity            String?   // High, Medium, Low (if available or inferred)
  
  // JSON diff storage
  expectedState       String?   // JSON blob reference or inline
  actualState         String?   // JSON blob reference or inline
  diffSummary         String?   // Human-readable summary
  
  // Issue tracking (Trackly-style)
  status              String    @default("Open") // Open, UnderInvestigation, Resolved, Ignored
  assignedTo          String?   // User UPN or ID
  priority            String?   // Critical, High, Medium, Low
  
  // Remediation
  remediationScript   String?   // Generated PowerShell script
  remediatedAt        DateTime?
  remediatedBy        String?
  
  // Timestamps
  detectedAt          DateTime  @default(now())
  graphExpiresAt      DateTime? // 30-day native retention for fixed drifts
  resolvedAt          DateTime?
  
  // Relations
  tenant              Tenant    @relation(fields: [tenantId], references: [id])
  monitor             Monitor   @relation(fields: [monitorId], references: [id])
  baseline            Baseline  @relation(fields: [baselineId], references: [id])
  comments            DriftComment[]
  auditLogs           DriftAuditLog[]
  
  @@index([tenantId, status])
  @@index([monitorId, detectedAt])
  @@index([assignedTo])
  @@index([status, priority])
}
```

### **DriftComments**
Collaborative investigation notes for drift items.

```typescript
model DriftComment {
  id          String   @id @default(cuid())
  driftId     String
  content     String
  createdBy   String   // User UPN or ID
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relations
  drift       Drift    @relation(fields: [driftId], references: [id], onDelete: Cascade)
  
  @@index([driftId, createdAt])
}
```

### **DriftAuditLog**
Timeline of actions taken on drift items.

```typescript
model DriftAuditLog {
  id          String   @id @default(cuid())
  driftId     String
  action      String   // StatusChanged, Assigned, Resolved, CommentAdded, etc.
  oldValue    String?
  newValue    String?
  performedBy String   // User UPN or ID
  performedAt DateTime @default(now())
  
  // Relations
  drift       Drift    @relation(fields: [driftId], references: [id], onDelete: Cascade)
  
  @@index([driftId, performedAt])
}
```

---

## 2. Quota and Usage Tracking

### **QuotaTracking**
Tracks API quota consumption for reporting and alerts.

```typescript
model QuotaTracking {
  id                    String   @id @default(cuid())
  tenantId              String
  quotaType             String   // SnapshotMonthly, MonitorDaily
  periodStart           DateTime
  periodEnd             DateTime
  quotaLimit            Int      // 20000 for snapshots, 800 for monitors
  quotaConsumed         Int      @default(0)
  lastUpdatedAt         DateTime @updatedAt
  
  // Relations
  tenant                Tenant   @relation(fields: [tenantId], references: [id])
  
  @@unique([tenantId, quotaType, periodStart])
  @@index([tenantId, quotaType])
}
```

---

## 3. User Preferences and App Configuration

### **UserPreferences**
Stores user-specific portal settings.

```typescript
model UserPreference {
  id              String   @id @default(cuid())
  userId          String   @unique // Entra user ID or UPN
  defaultTenantId String?
  emailAlerts     Boolean  @default(true)
  teamsAlerts     Boolean  @default(false)
  theme           String?  @default("system") // light, dark, system
  preferences     String?  // JSON blob for extensibility
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
}
```

### **ReportJobs**
Tracks compliance report generation requests.

```typescript
model ReportJob {
  id            String   @id @default(cuid())
  tenantId      String?
  reportType    String   // ComplianceAudit, DriftHistory, BaselineReport
  format        String   // PDF, CSV
  parameters    String   // JSON: date ranges, filters, baseline IDs
  status        String   @default("Pending") // Pending, Processing, Completed, Failed
  
  // Output
  blobStorageUrl String?
  downloadUrl    String?
  
  // Metadata
  requestedBy   String
  requestedAt   DateTime @default(now())
  completedAt   DateTime?
  expiresAt     DateTime? // Download link expiration
  
  @@index([tenantId, requestedAt])
  @@index([requestedBy])
  @@index([status])
}
```

---

## 4. Integration and Alerting

### **AlertConfiguration**
Webhook and notification settings per tenant.

```typescript
model AlertConfiguration {
  id                String   @id @default(cuid())
  tenantId          String   @unique
  teamsWebhookUrl   String?
  emailRecipients   String?  // JSON array of email addresses
  alertOnDrift      Boolean  @default(true)
  alertOnQuotaLimit Boolean  @default(true)
  thresholdPercent  Int      @default(80) // Alert at 80% quota
  isActive          Boolean  @default(true)
  createdAt         DateTime @default(now())
  updatedAt         DateTime @updatedAt
}
```

---

## 5. Schema Implementation Notes

### ORM Choice
- The schema examples use **Prisma** syntax for clarity
- Can be adapted to **Drizzle ORM** with equivalent type definitions
- Both ORMs provide type-safe database access and migration tooling

### Indexing Strategy
- Optimized for common query patterns:
  - Tenant-scoped lookups (`tenantId` indexes)
  - Status-based filtering (`status`, `isActive`)
  - Time-range queries (`createdAt`, `detectedAt`, `graphExpiresAt`)
  - Assignment tracking (`assignedTo`, `createdBy`)
- Additional indexes may be required based on production query analysis
- Use `EXPLAIN ANALYZE` to validate query performance in production

### Blob Storage Strategy
- **Large JSON payloads** (snapshots, drift states) stored in Azure Blob Storage
- Database stores **metadata and blob references only**
- Benefits:
  - Reduces database size and improves query performance
  - Enables cost-effective long-term archival
  - Supports large payloads without database row size limitations

### Soft Deletes (Recommended Enhancement)
- Consider adding `deletedAt` fields for audit trail requirements
- Enables data recovery and compliance with retention policies
- Prevents accidental data loss while maintaining referential integrity

### Multi-Tenancy and Data Isolation
- All core tables include `tenantId` for data isolation
- Row-level security can be enforced at:
  - **Application layer**: Next.js middleware filtering
  - **Database layer**: SQL Server Row-Level Security (RLS) policies
- Ensure tenant context is validated on every database query

### Security Considerations
- **Sensitive data encryption**:
  - Use Azure SQL Transparent Data Encryption (TDE)
  - Encrypt sensitive columns (e.g., webhook URLs, email addresses)
- **Audit logging**:
  - DriftAuditLog tracks all administrative actions
  - Consider adding system-wide audit table for compliance
- **Access control**:
  - Database credentials stored in Azure Key Vault
  - Use Managed Identity for secure service-to-database authentication

### Migration Strategy
- Use ORM migration tools (Prisma Migrate or Drizzle Kit)
- Version control all migration files
- Test migrations in staging environment before production
- Plan for zero-downtime deployments using blue-green strategy

### Performance Optimization
- **Connection pooling**: Configure appropriate pool sizes for Next.js API routes and background workers
- **Query optimization**: Use `SELECT` with specific columns instead of `SELECT *`
- **Pagination**: Implement cursor-based pagination for large drift/snapshot lists
- **Caching**: Use Redis for frequently accessed metadata (baselines, monitor configs)

---

## 6. Entity Relationship Diagram (Conceptual)

```
┌─────────────┐
│   Tenants   │
└──────┬──────┘
       │
       ├──────────────┬──────────────┬──────────────┬─────────────────┐
       │              │              │              │                 │
       ▼              ▼              ▼              ▼                 ▼
┌────────────┐  ┌────────────┐  ┌──────────┐  ┌─────────┐  ┌───────────────┐
│ Snapshots  │  │ Baselines  │  │ Monitors │  │ Drifts  │  │ QuotaTracking │
└─────┬──────┘  └─────┬──────┘  └────┬─────┘  └────┬────┘  └───────────────┘
      │               │              │              │
      └───────────────┴──────────────┴──────────────┤
                                                     │
                                      ┌──────────────┴──────────────┐
                                      │                             │
                                      ▼                             ▼
                              ┌───────────────┐          ┌──────────────────┐
                              │ DriftComments │          │  DriftAuditLog   │
                              └───────────────┘          └──────────────────┘

┌──────────────────┐     ┌─────────────┐     ┌────────────────────┐
│ UserPreferences  │     │ ReportJobs  │     │ AlertConfiguration │
└──────────────────┘     └─────────────┘     └────────────────────┘
```

---

## 7. Sample Queries

### Get Active Drifts for a Tenant
```sql
SELECT 
  d.id,
  d.resourceType,
  d.resourceName,
  d.status,
  d.priority,
  d.assignedTo,
  d.detectedAt,
  m.name AS monitorName,
  b.name AS baselineName
FROM Drift d
INNER JOIN Monitor m ON d.monitorId = m.id
INNER JOIN Baseline b ON d.baselineId = b.id
WHERE d.tenantId = @tenantId
  AND d.status IN ('Open', 'UnderInvestigation')
ORDER BY d.priority DESC, d.detectedAt DESC;
```

### Calculate Monthly Snapshot Quota Usage
```sql
SELECT 
  t.displayName,
  qt.quotaLimit,
  qt.quotaConsumed,
  (qt.quotaConsumed * 100.0 / qt.quotaLimit) AS percentUsed
FROM QuotaTracking qt
INNER JOIN Tenant t ON qt.tenantId = t.id
WHERE qt.quotaType = 'SnapshotMonthly'
  AND qt.periodStart <= GETDATE()
  AND qt.periodEnd >= GETDATE();
```

### Retrieve Drift Investigation Timeline
```sql
SELECT 
  dal.performedAt,
  dal.action,
  dal.oldValue,
  dal.newValue,
  dal.performedBy
FROM DriftAuditLog dal
WHERE dal.driftId = @driftId
ORDER BY dal.performedAt ASC;
```

---

This schema supports all functional requirements including issue tracking, archival metadata, quota management, and compliance reporting while maintaining clean separation between operational data (Azure SQL) and large payloads (Azure Blob Storage).
