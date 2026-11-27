# Terms of Service & End-User License Agreement (EULA) — LeaveFlow PTO

**Effective Date:** November 26, 2026  
**Product:** LeaveFlow PTO (`LeaveFlow PTO & OOO`) for Jira Cloud  
**Forge App ID:** `ari:cloud:ecosystem::app/9080f547-7210-4d6b-b5ea-c27e3c4a63b5`  
**Licensor / Vendor:** `Buddhadeb Mukherjee` (`staffnotes.help@gmail.com`)

---

## 1. Agreement & Scope

These Terms of Service ("**Terms**") govern your organization's ("**Customer**", "**you**") installation, access, and use of **LeaveFlow PTO** ("**App**"), an Atlassian Forge application for **Jira Cloud**, distributed via the Atlassian Marketplace by `Buddhadeb Mukherjee` ("**Vendor**", "**we**").

By installing, enabling, or using the App on a Jira Cloud site, you represent that you have authority to bind Customer to these Terms. If you are using the App on behalf of an organization, Customer accepts responsibility for all Authorized Users on its Jira Cloud site.

---

## 2. Relationship with Atlassian Marketplace Terms

- LeaveFlow PTO is procured, licensed, billed, and managed through the **Atlassian Marketplace**.
- Purchase orders, subscription tiers, seat counts, renewals, taxes, refunds, and evaluation trials are governed by the **Atlassian Marketplace Terms of Use** and your applicable **Atlassian Customer Agreement**, which take precedence over any conflicting billing provisions herein.
- In the event of any conflict between these Terms and mandatory Atlassian Marketplace terms, the Atlassian Marketplace terms prevail for marketplace transactions.

---

## 3. License Grant & Subscription Tiers

Subject to Customer's ongoing compliance with these Terms and active Atlassian Marketplace entitlement, Vendor grants Customer a **non-exclusive, non-transferable, non-sublicensable, revocable** license to use LeaveFlow PTO on the designated Jira Cloud site solely for Customer's internal business operations.

### 3.1 Trials, Free Tier, and Paid Subscriptions
- **Evaluation Trial:** Standard Atlassian Marketplace evaluation trials (typically 30 days) allow full testing of LeaveFlow PTO features prior to paid conversion.
- **User Tiers & Billing:** Subscription pricing scales with the licensed Jira Cloud user tier on the installed site as published on the Atlassian Marketplace listing (e.g., Free tier up to 10 Jira users where offered, and commercial per-user monthly/annual tiers above 10 users).
- **Production License Verification:** In `PRODUCTION` Jira Cloud environments (`app.licensing.enabled: true`), LeaveFlow PTO verifies license status via Atlassian Forge App Context (`checkLicenseStatus` / `assertActiveLicenseForMutation`). If a production subscription or evaluation trial expires or becomes inactive:
  - Write operations (submitting/reviewing/cancelling leave requests, editing OOO rules, updating policies/holidays, running manual or scheduled OOO sweeps, and generating CSV/ICS exports) are suspended until an active license is restored in Jira Administration (`Manage apps`).
  - Read-only views remain accessible so Jira Administrators can review existing schedules or renew the subscription without data loss.

---

## 4. Acceptable Use & Customer Responsibilities

Customer and its Jira Administrators are solely responsible for:
1. **Configuration Accuracy:** Setting appropriate `workweekDays`, regional and global holidays, employee region tags (`userRegions`), Line Manager assignments (`managerMap` / `teamManagerAccountIds`), annual leave allowances, vacation carryover caps, and Story Points custom field mappings.
2. **Jira Permissions & Workflows:** Ensuring Jira project workflows, issue security schemes, and permissions allow the LeaveFlow Forge app actor (and acting users for manual actions) to read issues and update assignees or post comments where Out-of-Office Auto-Reassignment is enabled.
3. **Human Resources & Legal Compliance:** LeaveFlow PTO is an engineering workflow, team availability, and sprint-planning companion inside Jira Cloud. It is **not** an authoritative HR payroll system, medical record repository, or legal compliance tool. Customer remains responsible for compliance with applicable employment, labor, and statutory leave laws.
4. **Restrictions:** Customer shall not (a) reverse engineer, decompile, or extract source code except as permitted by mandatory law, (b) bypass Forge license checks or scope boundaries, (c) resell, rent, or distribute the App as a standalone service bureau, or (d) store prohibited sensitive categories of data (such as medical diagnoses or payment card data) in free-text fields.

---

## 5. Data Privacy, Security & Zero-Egress Architecture

- LeaveFlow PTO executes exclusively on Atlassian Forge (`Runs on Atlassian`) and stores all application records in tenant-isolated Atlassian Forge Storage (`@forge/kvs`), with **zero external HTTP egress** and **zero third-party sub-processors**.
- Customer retains all right, title, and interest in Customer Data processed within the App.
- Data handling, role-based masking of private leave reasons (`reason` / `reviewNote`), retention, and uninstall deletion are governed by the LeaveFlow PTO Privacy Policy (`docs/PRIVACY_POLICY.md`).

---

## 6. Intellectual Property & Feedback

Vendor retains all intellectual property rights in and to the App, including all software code, UI components, documentation, workflows, and enhancements. Any suggestions, enhancement requests, or feedback provided by Customer may be used by Vendor without restriction or royalty obligation.

---

## 7. Platform Availability, Support & Disclaimers

- **Support:** Commercial support, incident reporting, and target response times are described in `docs/SUPPORT.md`.
- **Atlassian Platform Dependencies:** LeaveFlow PTO depends on Atlassian Cloud, Jira Cloud REST/Agile APIs, and Atlassian Forge runtime availability (including Forge 25-second invocation limits, scheduled trigger execution windows, and Jira API rate limits). Vendor is not liable for delays, skipped reassignments, or downtime attributable to Atlassian Cloud outages, Jira workflow transition validators, or third-party Jira configuration conflicts.
- **Warranty Disclaimer:** EXCEPT AS EXPRESSLY REQUIRED BY APPLICABLE LAW OR ATLASSIAN MARKETPLACE COMMITMENTS, THE APP IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"** WITHOUT WARRANTIES OF ANY KIND, WHETHER EXPRESS, IMPLIED, OR STATUTORY, INCLUDING IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, OR NON-INFRINGEMENT.

---

## 8. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW:
1. IN NO EVENT SHALL VENDOR BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, OR LOSS OF PROFITS, REVENUE, DATA, OR GOODWILL ARISING OUT OF OR RELATED TO THE APP, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
2. VENDOR'S TOTAL AGGREGATE LIABILITY ARISING OUT OF OR RELATING TO THESE TERMS OR USE OF THE APP SHALL NOT EXCEED THE GREATER OF (A) THE TOTAL FEES ACTUALLY PAID BY CUSTOMER TO VENDOR FOR LEAVEFLOW PTO IN THE **TWELVE (12) MONTHS** PRECEDING THE EVENT GIVING RISE TO LIABILITY, OR (B) **USD $100**.

Nothing in these Terms limits liability where such limitation is prohibited by mandatory applicable law (including fraud, willful misconduct, or death/personal injury caused by negligence where required by statute).

---

## 9. Term, Suspension & Termination

- These Terms remain effective from the date Customer installs the App until Customer uninstalls the App or Customer's Marketplace subscription terminates.
- Vendor may suspend App features automatically in the event of an inactive/expired Production Marketplace license (`assertActiveLicenseForMutation`) or material breach of Section 4.
- Upon uninstallation from Customer's Jira Cloud site, Customer's license terminates immediately and Forge tenant storage is subject to Atlassian Cloud's Forge deprovisioning lifecycle.

---

## 10. General & Governing Provisions

- **Updates to Terms:** Vendor may update these Terms from time to time to reflect feature updates or legal requirements, publishing the revised Effective Date in the repository and Marketplace documentation. Continued use after notice constitutes acceptance.
- **Export Compliance:** Customer agrees to comply with applicable export control and sanctions laws governing cloud software usage.
- **Governing Law & Venue:** These Terms are governed by the laws of India without regard to conflict-of-law principles, and any disputes shall be resolved in the competent courts in India, except where mandatory consumer or local statutory provisions require otherwise.
- **Entire Agreement:** Together with the Privacy Policy (`docs/PRIVACY_POLICY.md`), Support Policy (`docs/SUPPORT.md`), and applicable Atlassian Marketplace agreements, these Terms constitute the entire agreement regarding LeaveFlow PTO.
