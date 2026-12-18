# Privacy Policy — LeaveFlow PTO

**Effective Date:** November 26, 2026  
**App Name:** LeaveFlow PTO (`LeaveFlow PTO & OOO`)  
**Platform:** Atlassian Forge (`nodejs22.x`, Native UI Kit `render: native`)  
**Forge App ID:** `ari:cloud:ecosystem::app/9080f547-7210-4d6b-b5ea-c27e3c4a63b5`  
**Publisher / Data Controller Contact:** `Buddhadeb Mukherjee` (`Workcraft Apps`) — `support@workcraftapps.in`

---

## 1. Zero-Egress Architecture ("Runs on Atlassian")

LeaveFlow PTO is architected strictly as a **zero-egress native Atlassian Forge application**:

- **100% Hosted on Atlassian Infrastructure:** All backend functions, scheduled triggers, and UI Kit (`render: native`) views execute inside Atlassian's Forge runtime (`nodejs22.x`).
- **Zero External Network Egress:** `manifest.yml` declares **no** `permissions.external` entries (`fetch`, `images`, `fonts`, `scripts`, or `frames`). LeaveFlow PTO makes zero outbound HTTP requests to any vendor server or third-party service.
- **Zero Third-Party Sub-Processors:** No customer data, Jira issue details, leave requests, or employee profiles leave the Atlassian Cloud boundary. There are no external analytics SDKs, cookies, advertising trackers, or third-party databases.
- **Tenant Isolation:** Every Jira Cloud installation stores data inside its own tenant-isolated Atlassian Forge Key-Value Store (`@forge/kvs`) namespace, encrypted in transit and at rest by Atlassian Cloud.

---

## 2. Data Stored in Atlassian Forge Storage (`@forge/kvs`, scope `storage:app`)

LeaveFlow PTO persists only the operational data required to manage team PTO, holiday calendars, Out-of-Office (OOO) auto-reassignment, and sprint capacity inside tenant-isolated Forge App Storage (`storage:app`):

| Forge KVS Key / Prefix | Record Type | Fields Stored | Purpose |
| :--- | :--- | :--- | :--- |
| `settings:policy` | `PolicySettings` | `workweekDays`, `annualAllowances`, `customLeaveTypes` (`key`, `label`, `annualAllowance`), `requireApproval`, `defaultHoursPerDay`, `autoReassignGlobalEnabled`, `defaultCommentTemplate`, `defaultTimeZone`, `carryoverEnabled`, `maxCarryoverDays`, `userRegions` (`accountId -> region`), `managerMap` (`accountId -> managerAccountId`), `teamManagerAccountIds`, `storyPointsFieldId` | Organization-wide leave quotas, regional holiday matching, Line Manager approval routing, carryover rules, timezone defaults, and Jira Story Points field configuration. |
| `holidays:all` | `HolidayEntry[]` | `id`, `date` (`YYYY-MM-DD`), `name`, `countryOrRegion` (optional), `createdAt` | Company and regional public holidays excluded from PTO deductions and sprint capacity calculations. |
| `leave:<id>` | `LeaveRequest` | `id`, `accountId`, `displayName`, `avatarUrl` (optional), `leaveType`, `durationMode` (`full` \| `half_am` \| `half_pm`), `startDate`, `endDate`, `workingDays`, `reason` (optional), `status` (`pending` \| `approved` \| `rejected` \| `cancelled`), `backupAccountId`, `backupDisplayName`, `timeZone`, `reviewerAccountId`, `reviewerDisplayName`, `reviewNote` (optional), `reviewedAt`, `createdAt`, `updatedAt` | Employee leave requests, half-day flags, designated backup handoff targets, and manager/admin approval audit trail. |
| `ooo:<accountId>` | `OooRule` | `accountId`, `displayName`, `enabled`, `startDate`, `endDate`, `backupAccountId`, `backupDisplayName`, `autoReassignEnabled`, `addCommentOnReassign`, `oooMessage` (optional), `timeZone`, `updatedAt` | Per-user Out-of-Office schedule, backup assignee preferences, comment opt-in, and timezone override. |
| `handoff:<timestamp>:<issueKey>:<id>` | `HandoffLogEntry` | `id`, `issueKey`, `issueId`, `fromAccountId`, `fromDisplayName`, `toAccountId`, `toDisplayName`, `reason`, `timestamp` | Immutable audit log of automatic and manual OOO Jira issue reassignments. |
| `handoff-guard:<issueId>` | `HandoffGuardRecord` | `toAccountId`, `timestampMs` | Ephemeral 5-minute (`300,000 ms`) loop-prevention guard preventing duplicate trigger reassignments on the same Jira issue. |

LeaveFlow PTO does **not** store Jira passwords, OAuth access tokens, user email addresses, issue descriptions, issue attachments, or Jira issue comments in `@forge/kvs`.

---

## 3. Data Accessed via Jira Cloud REST APIs (Transient Processing)

In addition to `@forge/kvs`, LeaveFlow PTO reads and updates Jira Cloud entities strictly within the customer's site using the scopes declared in `manifest.yml`:

- **User Profiles & Permissions (`read:jira-user`):** Reads `/rest/api/3/myself`, `/rest/api/3/mypermissions`, `/rest/api/3/user`, `/rest/api/3/users/search` (paginated active `atlassian` accounts), and `/rest/api/3/user/assignable/search` to display teammates, resolve IANA timezones, and verify Jira Site Admin (`ADMINISTER`) vs. project-scoped permissions (`ADMINISTER_PROJECTS` queried only when a `projectKey` is supplied).
- **Projects, Boards, Sprints & Fields (`read:project:jira`, `read:sprint:jira-software`, `read:board-scope:jira-software`, `read:jql:jira`):** Reads `/rest/api/3/project/{projectKey}`, `/rest/agile/1.0/board`, `/rest/agile/1.0/board/{boardId}/sprint`, `/rest/agile/1.0/sprint/{sprintId}/issue`, `/rest/api/3/field` (to auto-detect Story Points fields), and `/rest/api/3/search/jql` to calculate sprint availability and open-issue OOO reassignment candidates.
- **Issue Assignee & Handoff Comments (`read:issue-details:jira`, `read:jira-work`, `write:jira-work`):** Reads `/rest/api/3/issue/{issueIdOrKey}` and, when an assignee is away with an active backup chain, updates `/rest/api/3/issue/{issueIdOrKey}/assignee` and optionally posts a handoff comment via `/rest/api/3/issue/{issueIdOrKey}/comment`.

All Jira API responses are processed transiently in memory during the Forge invocation and are never transmitted outside Atlassian Cloud.

---

## 4. Leave Reason Privacy Masking & Export Controls

LeaveFlow PTO enforces server-side privacy and role-based access controls (`src/services/ptoLogic.ts`, `src/resolvers/index.ts`):

1. **Private Field Masking for Peers (`sanitizeRequestsForViewer`):**
   - `LeaveRequest.reason` (for example, sick leave or personal notes) and `LeaveRequest.reviewNote` are **stripped (`undefined`)** before data leaves the backend in `getGlobalDashboard`, `getProjectSprintSummary`, and `getIssueOooStatus` whenever the viewer is not:
     - the leave requester themselves (`req.accountId === viewer.accountId`),
     - a Jira Site Admin (`canManageOrg`), or
     - the requester's assigned/authorized Line Manager (`canReviewRequest`).
2. **Project Admin Isolation:**
   - Project Administrators of individual Jira projects do **not** receive organization-wide PTO Admin or approval access unless they hold Jira Site Admin (`ADMINISTER`) permission or are explicitly appointed as a Line Manager by a Site Admin.
3. **Public Issue Handoff Comments (`formatHandoffComment`):**
   - Automatic and manual Jira handoff comments use the leave type label and date window (or the user's explicit `oooMessage`) and **never** include private `LeaveRequest.reason` or `reviewNote` values.
4. **Privacy-Safe `.ics` Calendar Feeds (`exportTeamIcs` / `buildTeamIcs`):**
   - Generated RFC-5545 `.ics` feeds contain only employee display name, leave category, duration mode (Full / AM / PM), status, working day count, backup name, and holidays — **never** `reason` or `reviewNote`.
5. **Role-Gated CSV Exports (`exportLeaveCsv` / `buildLeaveCsv`):**
   - Restricted to Jira Site Admins (all org requests) and appointed Line Managers (only their own requests and those of their assigned direct reports). CSV cells apply spreadsheet formula-injection escaping. Exports are rendered inside the Jira UI for intentional local copy/save without external network transfers.

---

## 5. Data Residency, Retention, and Deletion

- **Data Residency:** Because all storage resides in `@forge/kvs`, customer data inherits Atlassian Forge data residency and Atlassian Cloud regional pinning configurations applicable to the customer's Jira Cloud site.
- **Retention While Installed:**
  - Leave requests, OOO rules, holidays, policy settings, and handoff audit logs remain in `@forge/kvs` for as long as the app is installed on the Jira Cloud site (prior-year approved vacation requests also support optional vacation carryover calculations).
  - Ephemeral `handoff-guard:*` entries expire after 5 minutes and are periodically pruned (`pruneExpiredGuardKeys`) during scheduled and manual OOO sweeps.
- **Deletion on Uninstall:**
  - Uninstalling LeaveFlow PTO from a Jira Cloud site immediately revokes all app permissions and triggers Atlassian Forge's tenant storage deprovisioning lifecycle in accordance with Atlassian Cloud's Forge data deletion policies.
- **Automated GDPR Reporting, Rectification & Erasure (`report:personal-data`):**
  - LeaveFlow PTO runs a daily scheduled privacy check (`leaveflow-privacy-sync`) using Atlassian Forge's Personal Data Reporting API (`privacy.reportPersonalData`).
  - If an Atlassian account has updated profile details (`status: "updated"`), LeaveFlow refreshes stored display names and avatar URLs from Jira Cloud.
  - If an Atlassian account is closed/erased (`status: "closed"`), LeaveFlow automatically deletes the closed user's leave requests and OOO rule, strips their references from policy mappings and backup/reviewer fields, and anonymizes handoff audit log entries.
- **Administrator & Data Subject Requests:**
  - Jira Site Admins can delete company holidays, remove custom leave types, update or clear user region and Line Manager mappings, disable OOO rules, and cancel leave requests directly within LeaveFlow PTO.
  - For formal privacy inquiries, GDPR/CCPA data subject access or erasure guidance, or post-uninstall verification questions, contact `support@workcraftapps.in` or open a request through our Support workflow (`docs/SUPPORT.md`). For security practices, encryption, RBAC, vulnerability SLAs, and incident response, see our [Security Policy](./SECURITY_POLICY.md).
