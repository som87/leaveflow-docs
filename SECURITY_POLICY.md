# Security Policy — LeaveFlow: PTO (Workcraft Apps)

**Effective Date:** December 19, 2026  
**Last Updated:** December 19, 2026  
**App Name:** LeaveFlow: PTO (`com.leaveflow.pto`)  
**Forge App ID:** `ari:cloud:ecosystem::app/9080f547-7210-4d6b-b5ea-c27e3c4a63b5`  
**Publisher / Partner:** Buddhadeb Mukherjee (`Workcraft Apps`)  
**Security Contact:** `support@workcraftapps.in`

---

## 1. Zero-Egress Architecture ("Runs on Atlassian")

**LeaveFlow: PTO** is built strictly as a **100% native Atlassian Forge application** with zero external infrastructure:

- **No Vendor-Operated Servers or Databases:** All compute, UI rendering (`render: native` UI Kit), scheduled triggers, and persistent storage (`@forge/kvs`) execute exclusively inside Atlassian's Forge runtime (`nodejs22.x`).
- **Zero External Network Egress:** `manifest.yml` declares **no** `permissions.external` entries (`fetch`, `images`, `fonts`, `scripts`, or `frames`). No outbound HTTP requests are made to vendor servers or third-party services.
- **No Third-Party Sub-Processors:** Customer data, Jira issue details, leave requests, and employee profiles never leave Atlassian Cloud. No external analytics SDKs, trackers, cookies, or third-party databases are embedded in the app.

---

## 2. Encryption, Tenant Isolation & Data Residency

- **Encryption in Transit & at Rest:** All API calls to Jira Cloud and all persistence inside Atlassian Forge Storage (`@forge/kvs`) are encrypted in transit and at rest by Atlassian Cloud infrastructure.
- **Tenant Isolation:** Every Jira Cloud installation stores data in its own tenant-isolated Forge Key-Value Store (`storage:app`) namespace; cross-tenant data access is structurally prevented by the Forge platform.
- **Data Residency:** Because all data resides inside Atlassian Forge Storage, LeaveFlow: PTO inherits the Atlassian Cloud data residency and regional pinning settings of the customer's Jira Cloud site.

---

## 3. Authentication, Authorization & Access Controls

- **No Credentials or Shared Secrets Stored:** LeaveFlow: PTO does not collect, store, or process Jira passwords, Personal Access Tokens (PATs), API keys, or external OAuth tokens. All requests authenticate through Atlassian Forge's managed invocation context (`api.asUser()` / `api.asApp()`).
- **Least-Privilege Role-Based Access Control (RBAC):**
  - **Jira Site Admins (`ADMINISTER`):** Only Jira Site Admins can modify organization policies, holidays, custom leave types, manager mappings, or run org-wide OOO sweeps.
  - **Project Admin Isolation:** Project Administrators do not inherit org-wide administrative or PTO approval privileges unless explicitly appointed as a Line Manager by a Site Admin.
  - **Line Manager Scoping & No Self-Approval:** Appointed Line Managers can review leave requests only for their assigned reports and are blocked from approving their own requests.
- **Server-Side Privacy Masking:** Private `LeaveRequest.reason` and `reviewNote` fields are stripped server-side (`sanitizeRequestsForViewer`) before returning data to peers who are not the requester, their assigned Line Manager, or a Jira Site Admin.
- **Export Controls:**
  - Role-gated CSV exports apply spreadsheet formula-injection escaping and are restricted to Jira Site Admins and authorized Line Managers.
  - RFC-5545 `.ics` calendar feeds and public Jira handoff comments never include private `reason` or `reviewNote` values.

---

## 4. Forge Permission Scopes & Least Privilege

LeaveFlow: PTO requests only the Jira Cloud and Forge scopes declared in `manifest.yml`:

- `read:project:jira`, `read:issue-details:jira`, `read:jql:jira`, `read:jira-work`, `write:jira-work` — read project/issue context, evaluate OOO rules, update assignees, and post optional handoff comments.
- `read:jira-user` — resolve teammate profiles, timezones, and Jira Site Admin / Project permissions.
- `read:sprint:jira-software`, `read:board-scope:jira-software` — compute active Scrum sprint and board capacity.
- `storage:app` — persist app settings, holidays, leave requests, OOO rules, handoff logs, and ephemeral loop guards inside tenant-isolated `@forge/kvs`.
- `report:personal-data` — execute daily GDPR personal data reporting and erasure synchronization via `privacy.reportPersonalData`.

---

## 5. Secure Development, Testing & Change Management

- **Static Type Checking & Automated Testing:** Changes are validated with strict TypeScript checks (`npm run typecheck`) and automated test suites (`npm test`), including unit, integration, rendering, and security-fuzz tests (`tests/security-fuzz.test.ts`).
- **Dependency Hygiene:** Production dependencies are monitored using `npm audit --omit=dev` and updated promptly when security advisories arise.
- **Logging Hygiene:** Runtime logs (`forge logs`) are limited to operational event diagnostics and do not intentionally record secrets, credentials, or private leave reasons.
- **Change & Permission Governance:** Any update adding elevated Forge permissions triggers Atlassian Forge's **major version** consent flow so customer Jira administrators must explicitly review and approve new scopes.
- **Licensing Enforcement:** Production write operations, exports, and automated sweeps verify active Atlassian Marketplace licensing (`app.licensing.enabled: true` / `assertActiveLicenseForMutation`).

---

## 6. Vulnerability Management & Remediation SLAs

Security vulnerabilities reported internally, by customers, through `npm audit`, or via Atlassian Marketplace Security are triaged by CVSS severity in alignment with the Atlassian Marketplace Security Bug Fix Policy:

| Severity | CVSS Score | Remediation Target |
| :--- | :--- | :--- |
| **Critical** | 9.0 – 10.0 | Within **10 days** |
| **High** | 7.0 – 8.9 | Within **4 weeks** |
| **Medium** | 4.0 – 6.9 | Within **12 weeks** |
| **Low** | 0.1 – 3.9 | Within **25 weeks** |

---

## 7. Security Incident Response

LeaveFlow: PTO maintains a formal Incident Response Plan covering four stages:

1. **Detect & Triage (0–4 Hours):** Monitor reports from `support@workcraftapps.in`, `ecosystem.atlassian.net`, and security advisories; inspect production Forge logs without exporting customer data; classify severity and tenant impact.
2. **Atlassian Notification (Within 24 Hours):** For any active or suspected security incident affecting LeaveFlow: PTO or customer data, open a **P1 severity incident ticket** with Atlassian Marketplace Security via `ecosystem.atlassian.net` within **24 hours** of awareness.
3. **Contain & Remediate:** Deploy an immediate containment patch via `forge deploy -e production` (or pause affected automation features), validate with `npm run typecheck && npm test`, and rotate developer/repository credentials immediately if any workstation or token exposure is suspected.
4. **Customer Communication & Post-Incident Review:** Notify affected Jira Cloud administrators with impact details, patched version, and any required admin action; add regression tests to `tests/security-fuzz.test.ts` or `tests/integration.test.ts` and update internal security documentation.

---

## 8. Data Retention, Erasure & Deprovisioning

- **Ephemeral Loop Guards:** `handoff-guard:*` entries expire after 5 minutes and are pruned periodically during OOO sweeps.
- **Automated Account Updates & Erasure:** The daily `leaveflow-privacy-sync` scheduled trigger calls Atlassian Forge's Personal Data Reporting API (`privacy.reportPersonalData`) to refresh updated display names/avatars and delete/anonymize data for closed Atlassian accounts.
- **Uninstall Deletion:** Uninstalling LeaveFlow: PTO immediately revokes app access and initiates Atlassian Forge's tenant storage deprovisioning lifecycle.

---

## 9. Responsible Disclosure & Security Contact

If you discover a potential security vulnerability or wish to request security information regarding **LeaveFlow: PTO**, please contact:

- **Security Email:** `support@workcraftapps.in`
- **Support & Security Portal:** `https://som87.github.io/leaveflow-docs/SUPPORT`
- **Privacy Policy:** `https://som87.github.io/leaveflow-docs/PRIVACY_POLICY`
- **Target Initial Acknowledgment:** Within **1 business day** for security reports (`P1`: within 4 business hours, Mon–Fri 09:30–18:30 IST).

Please include a clear description, reproduction steps, affected surface or Jira module, and anonymized issue keys/request IDs only. Do **not** include confidential medical or personal leave reasons or production secrets in email reports.
