# Final Comprehensive Design: ServiceNow Change Approval Support Service

This service is a stateful Spring Boot application designed to automate the assessment and execution of the ServiceNow Change Request (CR) approval process. It implements an Ingest-Assess-Persist architecture, ensuring that business intelligence—such as priority suggestions, readiness status, and lifecycle tracking—is calculated before data is stored and served via a RESTful API.

## 1. System Architecture
The application acts as an intelligence and orchestration layer between ServiceNow and Change Approvers.

**Core Data Flow:**
- `ServiceNow API` $\rightarrow$ `Ingestion Service` $\rightarrow$ `Logic Engines` $\rightarrow$ `Local Database`
- `REST API User` $\rightarrow$ 
`REST API (Questionnaire/Approval)` $\rightarrow$ `Local Database` $\rightarrow$ `ServiceNow API`

## 2. Component Detailed Design

### A. Integration Layer (`ServiceNowClient`)
Handles all communication with ServiceNow using Spring WebClient with Basic Authentication.

**Read Access:**
*   **Table API:** Queries `change_request` for core records.
*   **History API:** Queries `sys_audit` or `sys_history_line` to identify previous state transitions.
*   **Approval API:** Retrieves the comments or justification from the `sys_approval` table for approved records.

**Write Access:**
*   **submitApproval:** Updates the `change_request` state and the corresponding `sys_approval` record (decision, rationale, and category code) in ServiceNow.
*   **Requested Fields:** `sys_id`, `number`, `short_description`, `change_mode`, `start_date`, `priority`, `state`, `assigned_to`, `u_change_owner`.

### B. Logic Engines (The Intelligence Layer)
Executed during the ingestion pipeline before data is persisted to the database.

*   **PriorityCalculator:**
    *   **Logic:** Computes the time delta between `now()` and `ScheduledStartDate`. Maps this delta and the `ChangeMode` (Emergency, Normal, Standard) to a priority level.
    *   **Example:** Emergency + <24h $\rightarrow$ P1 (Critical).
    *   **Output:** `suggestedPriority` and `priorityReasoning`.
*   **LifecycleTracker:**
    *   **Resubmission Detection:** Sets `isResubmitted = true` if a previous Approved state is found in either the ServiceNow audit history OR the local `ApprovalEntity` logs.
    *   **Approval Logger:** When a CR is ingested in the Approved state, it extracts the rationale from the Approval API and logs: `[APPROVAL] CR {number} approved. Rationale: {text}.`
*   **ReadinessValidator:**
    *   **Logic:** Checks the local database for the existence of a `QuestionnaireEntity` record linked to the id.
    *   **Output:** `questionnaireSubmitted` (boolean) and `readinessStatus` (Ready vs Awaiting Questionnaire).

### C. Ingestion & Persistence Layer
*   **IngestionService:** Orchestrates the sync process: `Fetch` $\rightarrow$ `Assess` $\rightarrow$ `Upsert to DB`. It records the outcome of every run in the `SyncLogEntity`.
*   **Persistence:** Uses Spring Data JPA (PostgreSQL/H2).
    *   **ChangeRequestEntity:** Stores raw ServiceNow data and the results of all logic engines.
    *   **ApprovalEntity:** Stores a historical log of every decision (Internal/External) for audit and resubmission tracking.
    *   **QuestionnaireEntity:** Stores the responses submitted by the Change Owner.
    *   **AttachmentEntity:** Stores metadata for files uploaded with the questionnaire (files stored on disk).
    *   **SyncLogEntity:** Stores execution metadata for synchronization runs.

## 3. REST API Specification
The API serves data from the local database for high performance and follows strict RESTful resource naming.

| Endpoint | Method | Resource | Description |
| :--- | :--- | :--- | :--- |
| `/api/changes` | GET | `Collection<Change>` | uery changes. Params: `status` (filter), `readyOnly` (filter by questionnaire), `orderBy` (sort field, e.g., `startDate`, `priority`). Assessment data is included by default. ||
| `/api/changes/{id}` | GET | `Change(id)` | Deep-dive into a specific CR's current assessment and full history. |
| `/api/changes/{id}/questionnaires` | POST | `Questionnaire` | Local submission. `Content-Type: multipart/form-data`. Accepts JSON answers and binary files. Marks CR as "Ready" in the local DB. |
| `/api/changes/{id}/approvals` | POST | `Approval` | Submit decision, rationale, and category code to ServiceNow. Blocks if `readinessStatus` is not "Ready". |
| `/api/synchronizations` | POST | `Synchronization` | Triggers the `Ingest` $\rightarrow$ `Assess` $\rightarrow$ `Persist` pipeline. |
| `/api/synchronizations/logs` | GET | `Collection<SyncLog>` | Retrieves history of synchronization runs, including status and records processed. |

## 4. Data Models

### ChangeRequestEntity (Database)
*   **Identity:** `id` (PK - maps from ServiceNow `sys_id`), `number`.
*   **Ownership:** `changeOwnerStaffId`, `assigneeStaffId`.
*   **SNOW Data:** `changeMode`, `startDate`, `currentPriority`, `state`.
*   **Assessment:** `suggestedPriority`, `priorityReasoning`, `isResubmitted`, `questionnaireSubmitted`, `readinessStatus`.
*   **Metadata:** `lastSyncedAt`.

### ApprovalEntity (Database)
*   **Identity:** `id` (PK).
*   **Link:** `changeId` (FK to `ChangeRequestEntity.id`).
*   **Details:** `approverStaffId`, `decision` (APPROVED/REJECTED), `categoryCode`, `rationale`, `decisionAt`.
*   **Provenance:** `source` (INTERNAL/EXTERNAL).

### QuestionnaireEntity (Database)
*   **Identity:** `id` (PK).
*   **Link:** `changeId` (FK to `ChangeRequestEntity.id`).
*   **Content:** `answers` (JSON/Text), `submittedAt` (Timestamp).

### AttachmentEntity (Database)
*   **Identity:** `id` (PK).
*   **Link:** `questionnaireId` (FK to `QuestionnaireEntity.id`).
*   **Metadata:** `fileName`, `contentType`, `filePath`, `fileSize`, `uploadedAt`.

### SyncLogEntity (Database)
*   **Identity:** `id` (PK).
*   **Execution:** `startTime` (Timestamp), `endTime` (Timestamp), `status` (SUCCESS/FAILURE).
*   **Stats:** `recordsProcessed` (Integer), `errorMessage` (Text, optional).

## 5. Configuration & Verification

**application.yml**
```yaml
servicenow:
  instance-url: https://your-instance.service-now.com
  states: { pending: "-5", approved: "1" }
  fields: { owner: "u_change_owner", assignee: "assigned_to" }
  priority-matrix: { emergency-hours: 24, normal-hours: 72 }
storage:
  attachments-path: /var/app/attachments/
