# Support & Troubleshooting Guide — LeaveFlow PTO

**Product:** LeaveFlow PTO (`LeaveFlow PTO & OOO`) for Jira Cloud  
**Forge App ID:** `ari:cloud:ecosystem::app/9080f547-7210-4d6b-b5ea-c27e3c4a63b5`  
**Publisher / Vendor:** `Buddhadeb Mukherjee`  
**Support Contact:** `staffnotes.help@gmail.com`

---

## 1. Atlassian Marketplace Support Workflow & SLA Expectations

### 1.1 How to Report an Incident or Ask a Question
1. **Submit a Ticket:** Email `staffnotes.help@gmail.com`.
2. **Include Diagnostic Context** (no sensitive personal leave reasons required):
   - Jira Cloud site URL (e.g., `your-company.atlassian.net`) and Marketplace **SEN / Entitlement ID**
   - Installed LeaveFlow PTO version (visible under **Jira Administration -> Apps -> Manage apps**)
   - Affected Jira surface (`LeaveFlow PTO & OOO` Global Hub, `Team Leave & Capacity` Project Page, `Leave & OOO Status` Issue Panel, or OOO Auto-Reassignment trigger)
   - Reproduction steps, approximate UTC timestamp, and any error message shown in the Jira UI
   - *(If self-hosted / dev environment)* Relevant output from `forge logs --non-interactive`
3. **Never Transmit Sensitive HR Details:** Because LeaveFlow PTO is zero-egress (`Runs on Atlassian`), our support team has no remote access to your `@forge/kvs` data. Do not paste confidential medical or personal leave reasons into support tickets; share anonymized request IDs or Jira issue keys only when needed.

### 1.2 Target Response & Resolution SLAs

| Severity | Definition | Target Initial Response | Update Cadence |
| :--- | :--- | :--- | :--- |
| **P1 — Critical** | Complete app unavailability or production crash blocking all Jira users from accessing LeaveFlow PTO across the site. | **Within 4 business hours** | Every 4 hours until mitigated |
| **P2 — High** | Major workflow degraded (e.g., OOO auto-reassignment failing across all issues, bulk approvals failing, or licensing state mismatch on an active subscription). | **Within 1 business day** | Daily until resolved |
| **P3 — Normal** | Non-blocking functional issue, Story Points field override guidance, timezone display edge case, or single-project configuration issue. | **Within 2 business days** | Every 2 business days |
| **P4 — Low** | Feature requests, UX feedback, general configuration or Marketplace billing questions. | **Within 3 business days** | As needed |

*Business hours: Monday–Friday, 09:30–18:30 IST (UTC+05:30).*

---

## 2. Troubleshooting Guide

### 2.1 Timezone Sync & Off-By-One "Active Today" Status

**Symptom:** An employee's leave or manual OOO status flips a day early/late, or shows the wrong `effectiveTodayIso` date.

**How LeaveFlow Resolves Timezones (`resolveEffectiveTodayIso`):**
1. **Client Browser Timezone (`preferTimeZone`):** Passed automatically via `Intl.DateTimeFormat().resolvedOptions().timeZone` during UI calls.
2. **User's Saved OOO Rule Timezone (`OooRule.timeZone`)**
3. **User's Active/Recent Leave Request Timezone (`LeaveRequest.timeZone`)**
4. **Organization Default Timezone (`PolicySettings.defaultTimeZone`)** — used by background triggers when no user timezone is stored.
5. **Jira Profile Timezone (`myself.timeZone` / `assignee.timeZone`)**, falling back to `UTC` if unset or non-IANA.

**Fix Steps:**
- **For the Organization:** A Jira Site Admin should open **LeaveFlow PTO & OOO -> Holidays & Policy -> Organization Leave Policy**, select the primary IANA timezone (e.g., `America/New_York`, `Europe/Berlin`, `Asia/Kolkata`) in **Default Workspace Timezone**, and click **Save Leave Policy**.
- **For Distributed Teammates:** Have the teammate open **OOO Auto-Reassign**, select their local IANA timezone, and click **Save OOO Settings** — the hourly scheduled OOO sweep will evaluate their leave start/end dates in their saved local timezone.

---

### 2.2 OOO Auto-Reassignment Trigger & Hourly Sweep Issues

**Symptom A: Newly assigned issue was NOT reassigned when assignee is away.**  
Check the following in order:
1. **Global & Personal Toggles:** Verify **Auto-Reassign Global Enabled** is enabled under **Holidays & Policy -> Organization Leave Policy**, and the user's **OOO Auto-Reassign** page has **Enable automatic issue reassignment** toggled on.
2. **Active Leave or Manual OOO Window:** Leave requests must have status `approved` (not `pending`) and cover `effectiveTodayIso`. Manual OOO must be toggled `enabled` (with matching `startDate`/`endDate` if set).
3. **Valid Backup Chain (`resolveBackupChain`):** A backup teammate must be configured on the approved leave or OOO rule. If the backup is also away, LeaveFlow follows up to **3 hops**. Circular delegation (e.g., `Alice -> Bob -> Alice`) or >3 away hops safely leaves the issue untouched rather than bouncing indefinitely.
4. **5-Minute Loop Guard (`handoff-guard:<issueId>`):** If LeaveFlow reassigned the issue within the past **5 minutes (`300,000 ms`)**, subsequent automatic trigger invocations skip the issue to avoid bounce loops. Use **Reassign Open Issues** (manual sweep) or the Issue Panel's 1-click **Reassign** button to override immediately.
5. **Jira Permissions / Workflow Validators:** Automatic triggers run as the Forge app actor (`api.asApp()`). Ensure your Jira project **Permission Scheme** grants **Assign Issues**, **Assignable User**, and **Add Comments** to the app actor (or project role `atlassian-addons-project-access`), and that workflow transition rules/issue security schemes do not block reassignment.

**Symptom B: Pre-existing open tickets assigned *before* PTO started were not reassigned at midnight.**  
- LeaveFlow registers both a real-time assignment trigger (`avi:jira:assigned:issue`) and an hourly Forge `scheduledTrigger` (`leaveflow-daily-ooo-sweep`, `interval: hour`).
- Wait up to **1 hour** after the leave window starts in the user's effective timezone for `handleDailyOooSweep` to scan unresolved tickets (`assignee = "<accountId>" AND resolution = Unresolved`), or run **Reassign Open Issues** (**OOO Auto-Reassign** tab) / **Sweep All OOO Open Issues** (**Admin Dashboard** tab) immediately.
- Note: On very large Jira sites, `handleDailyOooSweep` includes a Forge timeout safety buffer (`5000 ms` remaining invocation time) and processes up to 300 open issues per away user per run.

---

### 2.3 Jira Story Points Field Detection & Sprint Capacity Math

**Symptom A: Assigned Story Points show `0 pts` on Team-Managed (Next-Gen) or customized Jira projects.**  
- By default, `detectStoryPointsFieldId` checks `/rest/api/3/field` automatically in this order:
  1. Explicit `storyPointsFieldId` saved in **Holidays & Policy -> Organization Leave Policy** (must match `customfield_<digits>`).
  2. Field named exactly **`Story Points`** (case-insensitive — classic Company-managed Jira).
  3. Field named exactly **`Story point estimate`** (case-insensitive — Team-managed / Next-gen Jira).
  4. First numeric field whose name contains `"story point"`.
  5. Fallback `customfield_10016`.
- **Fix:** If your site uses a localized or renamed Story Points custom field (e.g., `"Effort Points"`), locate its `customfield_XXXXX` ID in **Jira Settings -> Issues -> Custom fields**, enter it in **Holidays & Policy -> Jira Story Points Field ID**, and save.

**Symptom B: Multiple Scrum Boards or Missing Sprints.**  
- If a project has more than one Scrum board, `Team Leave & Capacity` displays a **Scrum Board** dropdown (`Select`) so you can switch between boards.
- If no active or future Scrum sprint exists (e.g., Kanban or Jira Work Management projects), LeaveFlow automatically calculates a **14-day rolling planning window** starting today and displays an informational banner.

**Symptom C: Regional Holidays Deducting for the Wrong Country.**  
- Open **Holidays & Policy -> Employee Regions & Line Managers** and ensure each employee's **Holiday Region** matches the **Region** tag on your regional holidays (case-insensitive, e.g., `US`, `IN`, `UK`).
- Holidays with an empty Region or `Global` / `All` / `All Regions` / `*` apply to all employees universally.

---

### 2.4 Licensing, Trial Expiration & Permissions

**Symptom: Users see a license banner and cannot submit, approve, export, or sweep OOO issues in Production.**  
- LeaveFlow enforces `app.licensing.enabled: true` in `PRODUCTION` Jira Cloud environments (`assertActiveLicenseForMutation`).
- **Fix:** A Jira Site Admin must open **Jira Administration -> Apps -> Manage apps -> LeaveFlow PTO** and verify that the Atlassian Marketplace subscription or 30-day evaluation trial is **Active**. Once renewed/activated, write actions and automated OOO sweeps resume immediately without losing stored data.

**Symptom: A Project Admin or Team Lead cannot approve PTO requests.**  
- For security, Jira Project Admins of individual projects do **not** automatically gain org-wide PTO Admin or approval rights.
- **Fix:** A Jira Site Admin (`ADMINISTER`) must open **Holidays & Policy -> Employee Regions & Line Managers**, assign the manager under **Assigned Line Manager** for their direct reports, and/or check **Grant Team Manager approval role**. Appointed Line Managers gain access to **Team Schedule & Approvals** and the **Manager Dashboard** (scoped strictly to their reports and excluding self-approval).

---

## 3. Useful Atlassian Forge CLI Diagnostics (Developers / Internal Admins)

```bash
# Inspect live backend & scheduled trigger logs
forge logs --non-interactive --environment production

# Verify installation status across Jira Cloud sites
forge install list --non-interactive

# Validate manifest and UI Kit compliance
forge lint --non-interactive
```
