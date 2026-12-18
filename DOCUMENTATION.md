# LeaveFlow PTO — Documentation & User Guide

**Product:** LeaveFlow PTO (`LeaveFlow PTO & OOO`) for Jira Cloud  
**Publisher:** Buddhadeb Mukherjee (`support@workcraftapps.in`)  
**Platform:** Atlassian Forge (`Runs on Atlassian` — Zero External Egress)

**LeaveFlow PTO** is a 3-in-1 native Atlassian Forge app for Jira Cloud combining team PTO & half-day leave management, automated Out-of-Office (OOO) Jira issue reassignment, and Scrum/Kanban sprint capacity planning — with **zero external servers** and **zero external network egress**.

---

## 1. Jira Modules Overview

| Jira Location | Title in Jira | What It Does |
| :--- | :--- | :--- |
| **Jira Top Navigation / Apps** | `LeaveFlow PTO & OOO` | 5-tab workspace for personal PTO balances & requests, team schedule & approvals, OOO rules, holidays & org policy, and the Admin/Manager Command Dashboard (including CSV & `.ics` exports). |
| **Jira Project Sidebar** | `Team Leave & Capacity` | Multi-board Scrum sprint (or 14-day Kanban rolling window) capacity calculator deducting approved full/half-day PTO and regional holidays, paired with Story Points workload. |
| **Jira Issue Glance Panel** | `Leave & OOO Status` | Live indicator on every Jira issue showing whether the assignee is available or out of office, suggested multi-hop backup teammate, 1-click reassignment, and recent handoff history. |

---

## 2. Jira Admin Quick-Start Setup

After installing LeaveFlow PTO, a Jira Site Admin (`ADMINISTER`) should open **Apps → LeaveFlow PTO & OOO → Holidays & Policy**:

1. **Workspace Timezone & Workweek Days:**
   - Open **Organization Leave Policy**.
   - Select your organization's default IANA timezone (e.g., `America/New_York`, `Europe/London`, `Asia/Kolkata`) and check active workweek days (`Mon`–`Sun`, defaulting to `Mon–Fri`).
2. **Leave Allowances, Carryover & Custom Types:**
   - Set annual allowances for built-in types (*Vacation / PTO*, *Sick Leave*, *Personal*, *Parental Leave*, *Unpaid Leave*), optionally enable **Vacation Carryover** (`maxCarryoverDays`), and add custom leave types (e.g., *Volunteer Day*, *Study Leave*).
   - Choose whether **Manager Approval** is required and optionally specify a custom **Jira Story Points Field ID** (`customfield_<digits>`) if not using standard `"Story Points"` / `"Story point estimate"`.
3. **Company & Regional Holidays:**
   - Add universal holidays (leave Region blank or set `Global` / `All`) and country/region-specific holidays (e.g., `US`, `IN`, `UK`).
4. **Employee Regions & Line Managers:**
   - Map teammates to their holiday region so regional holidays only deduct from matching employees.
   - Assign each teammate's **Line Manager** and/or grant **Team Manager** approval status so engineering leads can approve PTO for their direct reports without needing Jira Site Admin permissions.
5. **OOO Auto-Reassignment Policy:**
   - Enable **Auto-Reassign Global Enabled** and customize the handoff comment template (`{{fromName}}`, `{{toName}}`, `{{reason}}`).

---

## 3. Using LeaveFlow PTO

### 3.1 My PTO & Request
- View remaining leave balances across built-in and custom leave types (including carried-over vacation days).
- Submit full-day, multi-day, or single-day **Half Day AM / PM (`0.5d`)** requests. Complementary AM + PM requests on the same date are allowed without conflict.
- Working days are calculated live against your org's workweek and your assigned regional holidays.
- If your selected backup already has overlapping leave or OOO, LeaveFlow shows a non-blocking **backup overlap warning**.
- Click **Export .ics Calendar** to generate an RFC-5545 calendar feed for Google Calendar, Outlook, or Apple Calendar directly in Jira with zero external egress.

### 3.2 Team Schedule & Manager Approvals
- View active and upcoming team absences and backup assignments (private `reason` and `reviewNote` fields are masked server-side from peers).
- Appointed Line Managers and Site Admins can approve or reject pending requests for their authorized teammates (self-approval is blocked).

### 3.3 OOO Auto-Reassignment (`OOO Auto-Reassign`)
- Enable manual OOO mode (with optional dates and custom OOO message), choose a default backup, and toggle handoff comments.
- **Instant + Hourly Automation:** Newly assigned Jira issues are reassigned immediately (`avi:jira:assigned:issue`), and pre-existing unresolved issues are swept every hour (`scheduledTrigger`).
- **Smart Backup Chains:** Follows up to **3 backup hops**, blocks circular delegation (`A -> B -> A`), and applies a **5-minute anti-bounce guard**.
- Click **Reassign Open Issues** to sweep your own open tickets immediately.

### 3.4 Admin & Manager Command Dashboard
- **KPIs & Analytics:** View total requests, pending queue, active OOO coverage gaps, and handoff activity.
- **Bulk Review & Filtering:** Filter by status, employee, leave type, and date window (`all`, `active`, `upcoming`, `past`), add an audit note, and approve/reject in bulk.
- **Org Sweep & Exports:** Site Admins can run **Sweep All OOO Open Issues** across all away teammates; Site Admins and Line Managers can export formula-safe CSV reports and privacy-safe `.ics` feeds.

### 3.5 Project Sprint & Kanban Capacity (`Team Leave & Capacity`)
- **Scrum Projects:** Automatically loads the active (or next future) sprint for your Scrum board and displays a **Scrum Board** switcher when a project has multiple Scrum boards.
- **Kanban & Business Projects:** Automatically calculates a **14-day rolling availability window** (`today` through `today + 13 days`) and counts unresolved project issues and Story Points per member.

### 3.6 Issue Glance Panel (`Leave & OOO Status`)
- Check whether an issue's assignee is **Available Today** or **Out of Office** (full day or AM/PM half-day), inspect their away dates and suggested backup, or click **Reassign** in one click.

---

## 4. Security, Privacy & Support

- **Runs on Atlassian (Zero-Egress):** Runs strictly on Atlassian Forge (`nodejs22.x`, UI Kit `render: native`, `@forge/kvs`) with zero external network calls.
- [Privacy Policy](./PRIVACY_POLICY.md)
- [Security Policy](./SECURITY_POLICY.md)
- [Terms of Service (EULA)](./TERMS_OF_SERVICE.md)
- [Support & Troubleshooting Guide](./SUPPORT.md)
