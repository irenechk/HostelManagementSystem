# Role-Based Deployment Procedures: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 7 – DevOps, CI/CD, Deployment and Project Closure  

> **Separation of Duties Notice:** This document strictly separates **project/deployment team responsibilities** (who build, test, authorize, and deploy SmartHostel) from the four **SmartHostel application user roles** (Student, Warden, Administrator, Maintenance Staff). No application user role receives server, database-host, or CI/CD infrastructure access.

---

## 1. Deployment Team Responsibilities

| Deployment / Project Role | Key Responsibilities |
| :--- | :--- |
| **Project Manager** | Coordinates release window, verifies milestone readiness (`M7`), grants final **Production release approval**, and authorizes emergency rollback if business/schedule impact occurs. |
| **Developer (Backend / Frontend / DB)** | Submits code changes, performs peer code reviews, prepares database migration scripts, and fixes defects identified in CI or Staging. |
| **QA / Test Engineer** | Validates automated test suites, executes Staging validation and UAT (`TC-*`), verifies post-deployment smoke checks, and confirms rollback verification. |
| **DevOps / Release Engineer** | Maintains CI/CD workflows, packages release artifacts, executes Staging and Production deployments, verifies pre-release backups, and executes rollback if triggered. |
| **System Administrator** | Manages campus server infrastructure, OS/network security, backup storage (`NFR-07`), and production health monitoring (`NFR-04`). |
| **University IT / Security Representative** | Reviews RBAC/security compliance (`NFR-01`, `NFR-02`), approves external SIS and FMS connectivity credentials, and co-authorizes production security readiness. |

---

## 2. Role-Based Application Access vs. Infrastructure Access

Within the deployed SmartHostel application, the four approved user roles remain strictly bound to their SRS permissions:

| Application Role | Application-Level Access | Infrastructure / Deployment Access |
| :--- | :--- | :--- |
| **Student** | Permitted student functions only (own profile, accommodation requests, own allocation, own fee status, visitor registration, own complaints). | None — no server, DB, or CI/CD access. |
| **Warden** | Assigned-hostel management functions (`H1`–`H4`: pending requests, allocation approval/rejection, occupancy, visitor logs, complaint assignment). | None — no server, DB, or CI/CD access. |
| **Administrator** | University-wide application administration (hostels, rooms, student records, user accounts/permissions, fee summaries, consolidated reports). | None — application admin permissions do **not** grant OS, server, or CI/CD access. |
| **Maintenance Staff** | Assigned complaint queue, progress updates, and resolution recording only. | None — no server, DB, or CI/CD access. |

---

## 3. Step-by-Step Release & Deployment Procedure

| Step | Activity | Responsible Role |
| :---: | :--- | :--- |
| **1** | Confirm release scope against approved SRS requirements and change log. | Project Manager / Business Analyst |
| **2** | Verify peer code review is approved on the target Git branch/PR. | Developer / System Designer |
| **3** | Confirm all CI build, static/security scan, and automated tests have passed. | DevOps Engineer / QA Engineer |
| **4** | Package and tag the immutable release artifact and DB migration scripts. | DevOps Engineer |
| **5** | Verify environment configuration and isolated secrets for Staging/Production. | DevOps Engineer / SysAdmin |
| **6** | Confirm daily backup status (`NFR-07`) and take a fresh pre-deployment DB snapshot. | DevOps Engineer / SysAdmin |
| **7** | Deploy the release artifact and migrations to the **Staging** environment. | DevOps Engineer |
| **8** | Perform Staging validation (4-role RBAC, duplicate-allocation check, SIS/FMS stub/staging check). | QA Engineer |
| **9** | Review Staging sign-off and issue formal **Production Release Approval**. | Project Manager / University IT Rep |
| **10** | Deploy the approved artifact to **Production** during the scheduled maintenance window. | DevOps Engineer |
| **11** | Execute post-deployment verification (health endpoint, 4-role login, occupancy & SIS/FMS check). | DevOps Engineer / QA Engineer |
| **12** | Record release version, timestamp, and verification outcome; communicate Go-Live status. | Project Manager / DevOps Engineer |

---

## 4. Deployment Access Control and Security

* **Least-Privilege Access:** Only authorized DevOps Engineers and System Administrators have deployment/server privileges; developers cannot push directly to Production.
* **Role-Based Infrastructure Permissions:** Git repository branch protection prevents direct commits to `main`; Production deployment jobs require protected environment approval.
* **Secure Credential Storage:** Database credentials and SIS/FMS API keys are stored in isolated environment secret stores—never hardcoded in source code or documentation.
* **Multi-Factor Authentication (MFA):** Required on Git, CI/CD, and server administration accounts where supported by university IT.
* **Audit Logs & Environment Separation:** All CI/CD runs, approvals, and server deployments are logged with actor timestamps; Development, Testing, Staging, and Production credentials remain strictly separated.

---

## 5. Rollback Procedure

*(Note: This is a planned recovery procedure; no actual rollback has been executed.)*

1. **Rollback Triggers:** Post-deployment health checks fail, critical RBAC or duplicate-allocation defects appear, SIS/FMS integration breaks core workflows, or unplanned downtime threatens `NFR-04` ($\ge 99.5\%$).
2. **Authorization:** The **Project Manager** or **DevOps / Release Engineer** (in coordination with the **System Administrator** for urgent outages) authorizes immediate rollback.
3. **Artifact Restoration:** Re-deploy the previous tagged stable release artifact to Production.
4. **Database & Migration Compatibility:** Prefer backward-compatible schema migrations. If a destructive or incompatible migration occurred, restore the pre-deployment database snapshot (taken in Step 6) within the $\text{RTO} \le 4\text{h}$ and $\text{RPO} \le 24\text{h}$ targets (`NFR-07`).
5. **Post-Rollback Verification:** Re-run Step 11 smoke checks (4-role login, room occupancy consistency, SIS/FMS read-only connectivity).
6. **Incident Documentation:** Log the root cause in [Defect_Log.md](../05_Testing_and_Quality_Assurance/Defect_Log.md) and update the relevant risk in the RMMM monitoring record before attempting a new release.

---

## 6. Deployment Workflow Diagram

```mermaid
flowchart TD
    Prep["Steps 1-6: Scope, Review, CI Pass, Artifact & Pre-Deploy Backup"] --> StgDeploy["Step 7: Deploy to Staging"]
    StgDeploy --> StgVal{"Step 8: Staging Validation & UAT Pass?"}
    StgVal -->|No| FixDev["Reject Release & Fix in Development"]
    StgVal -->|Yes| ProdApp{"Step 9: Production Release Approved?"}
    ProdApp -->|No| Hold["Hold Release"]
    ProdApp -->|Yes| ProdDeploy["Step 10: Deploy to Production"]
    ProdDeploy --> PostVer{"Step 11: Post-Deployment Checks Pass?"}
    PostVer -->|Yes| Record["Step 12: Record Release & Monitor (NFR-04)"]
    PostVer -->|No| AuthRB["Authorize Rollback"]
    AuthRB --> Restore["Restore Previous Stable Artifact & Pre-Deploy DB Snapshot"]
    Restore --> VerRB["Verify Post-Rollback Health & Log Incident"]
```
