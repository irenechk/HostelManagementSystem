# DevOps and CI/CD Plan: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 7 – DevOps, CI/CD, Deployment and Project Closure  

> **Planning Notice:** SmartHostel is currently an academic design and planning case study; no application code has been written and no CI/CD pipeline or tools have been installed or executed yet. All tools, stages, and environments below are **proposed** for future implementation.

---

## 1. DevOps Overview for SmartHostel

**DevOps** is a set of software engineering practices that connects software development (**Dev**), quality assurance, and IT operations (**Ops**) through shared workflows and automation.

For **SmartHostel**, DevOps is valuable because:
* **Prevents Manual Deployment Errors:** Replaces ad-hoc server uploads with repeatable, automated build, test, and migration checks (`R-12` in [Risk_Register.md](../04_Project_Estimation_and_Planning/Risk_Register.md)).
* **Protects Data Integrity:** Ensures database constraints (single active allocation per student, room capacity limits) and RBAC guards (`NFR-02`, `NFR-05`) are verified automatically before any release reaches staging or production.
* **Supports Availability Targets:** Structured verification and rollback readiness help protect the $\ge 99.5\%$ monthly availability target (`NFR-04`).

---

## 2. CI/CD Pipeline Concept

* **Continuous Integration (CI):** Developers commit code changes frequently to a shared Git repository. Each commit or pull request triggers automated peer review, build compilation, static/security checks, and automated unit/integration tests. Failed checks block the change from merging.
* **Continuous Delivery vs. Continuous Deployment (CD):**
  * **Continuous Delivery** packages approved builds into versioned artifacts, deploys them to Testing and Staging environments, and requires **explicit human authorization** before releasing to Production.
  * **Continuous Deployment** automatically pushes every passing build to Production without manual approval.
  * **SmartHostel Approach:** SmartHostel adopts **Continuous Delivery** (not automatic production deployment) so the Project Manager, QA Lead, and University IT/Security contacts can verify staging results, backup readiness, and SIS/FMS connectivity before campus Go-Live.

---

## 3. Proposed 12-Stage CI/CD Pipeline

| # | Stage | Purpose | Main Activity | Responsible Role | Expected Output | If Stage Fails |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Source Code Management** | Maintain versioned code history | Commit feature/fix branch to Git repository | Developer | Versioned commit / Pull Request | Developer resolves merge conflicts locally |
| **2** | **Code Review** | Verify design & RBAC compliance | Peer review against SRS & UML design | Senior Developer / System Designer | Approved Pull Request | Changes requested; merge blocked |
| **3** | **Build** | Confirm code compiles/bundles cleanly | Run application build and dependency check | CI Runner (DevOps) | Compiled build output | Build aborted; Developer notified |
| **4** | **Static Code & Security Checks** | Catch syntax, lint, and secret leaks | Run linter, static analyzer, dependency & secret scan | CI Runner (DevOps) | Clean lint & security scan report | Pipeline fails; no artifact built |
| **5** | **Automated Testing** | Verify logic, RBAC, and concurrency | Run unit, RBAC, fee-validation, and DB concurrency tests (`FR-01`–`FR-12`) | QA Engineer / CI Runner | Automated test pass report | Pipeline fails; defects logged in [Defect_Log.md](../05_Testing_and_Quality_Assurance/Defect_Log.md) |
| **6** | **Artifact Packaging** | Create immutable release bundle | Package application & DB migration scripts (e.g., container image) | DevOps Engineer / CI Runner | Versioned release artifact | Packaging halted; build investigated |
| **7** | **Staging Deployment** | Mirror production for pre-release checks | Deploy artifact and run DB migrations on Staging | DevOps Engineer | Running Staging instance | Staging deployment rolled back |
| **8** | **Staging Validation** | Verify end-to-end flows & integrations | Run smoke, UAT, and Mock/Staging SIS & FMS checks (`NFR-08`) | QA Engineer / Business Analyst | Staging sign-off record | Release rejected; defect assigned |
| **9** | **Production Approval** | Enforce governance before campus release | Review QA sign-off, backup readiness (`NFR-07`), and release window | Project Manager / Release Approver | Formal Production release approval | Deployment held until blockers resolved |
| **10** | **Production Deployment** | Release approved build to campus server | Take pre-release DB backup; deploy artifact & migrations | DevOps Engineer | Live Production release | Abort rollout; initiate Rollback |
| **11** | **Post-Deployment Verification** | Confirm live health & core workflows | Verify health checks, 4-role login, occupancy & SIS/FMS connectivity | DevOps Engineer / QA | Verified healthy release note | Trigger Rollback immediately |
| **12** | **Monitoring & Rollback** | Protect `NFR-04` ($\ge 99.5\%$) uptime | Monitor error rates, latency (`NFR-03`), and logs; roll back if degraded | DevOps Engineer / SysAdmin | Operational metrics or rollback incident log | Restore previous stable artifact & DB state |

---

## 4. Proposed Lightweight Toolchain

*(All tools below are proposed for implementation; none are currently installed or configured.)*

| Category | Proposed Tool | Justification for SmartHostel |
| :--- | :--- | :--- |
| **Version Control** | Git & GitHub | Standard, lightweight branching and pull-request review for a 9-contributor academic team. |
| **CI/CD Automation** | GitHub Actions | Free/lightweight workflow automation integrated directly with GitHub repositories. |
| **Automated Testing** | Framework matching chosen stack (e.g., PyTest / Jest) | Executes Phase 5 unit, RBAC, and concurrency test suites automatically. |
| **Containerization** | Docker | Ensures Development, Testing, Staging, and Production run identical runtime environments (`R-12`). |
| **Config & Secrets** | Environment variables / CI secret store | Keeps DB passwords and SIS/FMS credentials out of source code. |
| **Monitoring & Logging** | Lightweight server health checks & structured logs | Tracks uptime for `NFR-04` ($\ge 99.5\%$) and integration errors (`NFR-08`). |

---

## 5. Environment Strategy

Changes promote strictly one-way from **Development → Testing → Staging → Production**:
1. **Development:** Local developer workstations using fictional seed data and local Mock SIS/FMS stubs.
2. **Testing (QA):** Isolated server running automated Phase 5 test suites (`TC-AUTH-*`, `TC-ALLOC-*`, `TC-FEE-*`, `TC-VIS-*`, `TC-COMP-*`, `TC-NFR-*`).
3. **Staging:** Production-mirrored environment (4 hostels, 120 rooms, 260 beds baseline schema) used for UAT, backup/restore drills (`NFR-07`), and deployment dry runs.
4. **Production:** Internal university server serving Students, Wardens, Administrators, and Maintenance Staff with live SIS and FMS connections.

**Credential Separation:** Development, Testing, Staging, and Production each use isolated environment variables and secret stores. No real passwords, tokens, or private keys are ever committed to Git or included in documentation.

---

## 6. Quality and Security Gates

Before any release can reach Production, it must pass these gates tied to Phase 2 NFRs and Phase 5 QA:
* Peer code review approval (`WBS 1.5`).
* Clean build and zero unresolved critical static/security findings (`NFR-01`).
* Automated test pass across duplicate allocation (`FR-07`, `NFR-05`), capacity limits, fee validation (`FR-09`), and 4-role RBAC (`NFR-02`).
* Database migration dry-run verified on Staging without data loss.
* SIS and FMS integration checks verified (`NFR-08`).
* Daily backup and restore readiness confirmed (`NFR-07`: RPO $\le 24\text{h}$, RTO $\le 4\text{h}$).
* Explicit Production release approval (`Stage 9`).

---

## 7. CI/CD Pipeline Diagram

```mermaid
flowchart TD
    S1["1. Source Code Commit (Git)"] --> S2["2. Peer Code Review"]
    S2 -->|Changes Requested| S1
    S2 -->|Approved| S3["3. Automated Build"]
    S3 --> S4["4. Static & Security Checks"]
    S4 -->|Fail| FailCI["Notify Developer & Block Merge"]
    S4 -->|Pass| S5["5. Automated Testing (Unit, RBAC, Concurrency)"]
    S5 -->|Fail| FailCI
    S5 -->|Pass| S6["6. Package Release Artifact"]
    S6 --> S7["7. Deploy to Staging"]
    S7 --> S8["8. Staging Validation & UAT"]
    S8 -->|Fail| FailStg["Log Defect & Fix in Dev"]
    S8 -->|Pass| S9{"9. Production Release Approved?"}
    S9 -->|No| Hold["Hold Release"]
    S9 -->|Yes| S10["10. Pre-Release Backup & Production Deploy"]
    S10 --> S11{"11. Post-Deployment Verification Pass?"}
    S11 -->|Yes| S12["12. Ongoing Monitoring (NFR-04)"]
    S11 -->|No| Rollback["Execute Rollback to Previous Stable Release"]
```
