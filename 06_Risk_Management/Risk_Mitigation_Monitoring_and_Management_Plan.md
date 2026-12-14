# Risk Mitigation, Monitoring, and Management (RMMM) Plan: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 6 – Risk Management and RMMM  

---

## 1. Introduction

### 1.1 Purpose
This **Risk Mitigation, Monitoring, and Management (RMMM) Plan** defines how the **SmartHostel** project team will prevent, track, and respond to project, technical, security, and external integration risks throughout the 160-working-day lifecycle.

### 1.2 Relationship to the Phase 4 Risk Register
The Phase 4 [Risk_Register.md](../04_Project_Estimation_and_Planning/Risk_Register.md) serves as the authoritative baseline for risk identification and scoring (**12 risks**: `R-01` through `R-12`; **3 High**, **9 Medium**). This RMMM Plan does not alter those IDs, scores, or classifications; instead, it provides concrete mitigation, contingency, residual-risk, ownership, and escalation procedures for every identified risk.

### 1.3 Scope
This plan covers all SmartHostel project risks affecting the 4-hostel / 120-room / 260-bed baseline, the 4 user roles (**Student**, **Warden**, **Administrator**, **Maintenance Staff**), the 12 FRs and 8 NFRs, and the external **University SIS** and **University Fee Management System (FMS)** integrations. *(Note: These are planned risk-management procedures; no mitigation actions are claimed to have been executed yet.)*

---

## 2. Risk Management Objectives

1. Proactively reduce the probability and impact of threats to SmartHostel's core requirements (`FR-01`–`FR-12`, `NFR-01`–`NFR-08`).
2. Establish observable warning indicators so emerging risks are detected before impacting critical-path milestones (`M1`–`M8`).
3. Assign clear risk ownership across the project delivery team.
4. Prepare realistic contingency and fallback actions—particularly for external SIS/FMS failures and concurrency defects—to protect schedule, effort (30.80 PM / 666.0 person-days), and quality.

---

## 3. Risk Management Approach

The RMMM framework integrates three continuous activities:
* **Risk Mitigation (Proactive):** Actions taken *before* a risk occurs to lower its probability or potential impact (e.g., database unique constraints, RBAC matrix testing, early mock SIS/FMS stubs).
* **Risk Monitoring (Ongoing):** Tracking risk status, inspecting warning indicators, and re-evaluating scores during weekly/biweekly reviews and milestones.
* **Risk Management / Contingency (Reactive):** Pre-planned corrective and recovery actions executed immediately when a risk trigger occurs (e.g., activating offline fallback displays, reallocating float from `H`/`L` to `G`, or rolling back a failed deployment).

---

## 4. Risk Categories

The 12 risks from [Risk_Register.md](../04_Project_Estimation_and_Planning/Risk_Register.md) map to the following categories:
* **Technical / Data Integrity (`R-01`, `R-02`):** Concurrency and database-constraint threats to allocation uniqueness and room capacity.
* **External Integration (`R-04`, `R-05`):** Dependencies on external University SIS and Fee Management System availability and payload validity.
* **Security (`R-06`):** Role-based access control and data-privacy enforcement across the 4 user roles.
* **Operational & Logic (`R-03`, `R-07`, `R-08`):** Allocation workflow rules, daily backup/recovery, and complaint lifecycle tracking.
* **Project Management, Estimation & Resource (`R-09`, `R-10`, `R-11`):** Critical-path schedule adherence (160 days), KLOC estimation accuracy (8.0 KLOC), and team availability.
* **Deployment / DevOps (`R-12`):** Staging-to-production parity and campus availability (`NFR-04` $\ge 99.5\%$).

---

## 5. Risk Mitigation Plans (`R-01` to `R-12`)

### R-01: Duplicate Active Room Allocations
* **Category:** Technical / Data Integrity | **P:** 3 | **I:** 5 | **Score:** 15 | **Classification:** High | **Owner:** Backend / DB Developer
* **Mitigation Strategy:** Enforce allocation uniqueness at both the database and transaction-service levels rather than relying on UI checks.
* **Preventive Actions:**
  1. Add a partial unique database index/constraint ensuring at most one `Active` `RoomAllocation` per `studentId` (`WBS 1.5.1`).
  2. Wrap Warden approval (`FR-06`, `FR-07`) in an ACID transaction with row-level locking (`NFR-05`).
  3. Execute concurrency test `TC-ALLOC-009` and `TC-NFR-005` during QA (`WBS 1.6.1`).
* **Required Resources/Support:** ACID-compliant relational DBMS, Database Developer, QA Engineer.
* **Expected Outcome:** Concurrent approval requests for the same student cannot create two active allocations.

### R-02: Room Capacity Overrun
* **Category:** Technical / Data Integrity | **P:** 3 | **I:** 5 | **Score:** 15 | **Classification:** High | **Owner:** Backend / DB Developer
* **Mitigation Strategy:** Enforce fixed per-room bed capacities (Single=1, Double=2, Triple=3) atomically before committing allocations.
* **Preventive Actions:**
  1. Add database `CHECK` constraints (`occupiedBeds <= bedCapacity` and `occupiedBeds >= 0`) (`WBS 1.5.1`).
  2. Re-verify `availableBeds > 0` inside the same atomic transaction as `R-01` (`FR-07`).
  3. Prevent Administrators from reducing room capacity below active occupancy (`TC-ROOM-003`).
* **Required Resources/Support:** Relational DBMS constraints, Backend/DB Developer, QA concurrency tests (`TC-ALLOC-008`, `TC-ALLOC-009`).
* **Expected Outcome:** No room exceeds its configured bed capacity across all 120 rooms (260 beds).

### R-03: Incorrect Room Allocation
* **Category:** Operational / Logic | **P:** 2 | **I:** 5 | **Score:** 10 | **Classification:** Medium | **Owner:** Backend Developer
* **Mitigation Strategy:** Enforce mandatory state transitions requiring active SIS verification and explicit Warden approval.
* **Preventive Actions:**
  1. Require `SISIntegration.verifyStudentEligibility()` = Active before allowing request submission (`FR-02`, `FR-05`).
  2. Restrict `RoomAllocation` creation exclusively to the Warden approval endpoint (`FR-06`).
  3. Verify with `TC-ALLOC-002` and `TC-ALLOC-004`.
* **Required Resources/Support:** Backend Developer, Mock SIS test data, QA Engineer.
* **Expected Outcome:** Inactive students and unapproved requests cannot produce active allocations.

### R-04: SIS Integration Failure or Unavailability
* **Category:** External Integration | **P:** 4 | **I:** 4 | **Score:** 16 | **Classification:** High | **Owner:** Backend Developer
* **Mitigation Strategy:** Decouple SmartHostel development from live SIS availability using a clean `SISIntegration` interface and early mock stubs.
* **Preventive Actions:**
  1. Coordinate early with SIS Representatives (`WBS 1.2.1`–`1.3.1`) to confirm required read-only student fields.
  2. Build a Mock SIS service for development and QA (`WBS 1.5.2`, `1.6.1`).
  3. Implement timeouts, retry limits, and graceful error handling so local records are never corrupted (`NFR-08`).
* **Required Resources/Support:** SIS Representative coordination, Mock SIS stub, Backend Developer.
* **Expected Outcome:** SIS outages or delayed specs do not stall development or corrupt local SmartHostel data.

### R-05: Fee Management Integration Failure or Malformed Data
* **Category:** External Integration | **P:** 3 | **I:** 4 | **Score:** 12 | **Classification:** Medium | **Owner:** Backend Developer
* **Mitigation Strategy:** Strictly validate every FMS payload and default missing/invalid responses to *Unverified/Unavailable*.
* **Preventive Actions:**
  1. Implement `FeeStatus.validateRecord()` to verify `studentId` match and allow only `Paid`, `Pending`, or `Overdue` (`FR-09`).
  2. Reject/flag missing, malformed, or mismatched responses as *Unverified/Unavailable* (never `Paid`).
  3. Test all failure partitions using `TC-FEE-004` through `TC-FEE-007`.
* **Required Resources/Support:** FMS Representative coordination, Mock FMS stub, QA Engineer.
* **Expected Outcome:** Invalid or unavailable fee records are safely flagged for Warden review without false `Paid` displays.

### R-06: Unauthorized Role-Based Access
* **Category:** Security | **P:** 2 | **I:** 5 | **Score:** 10 | **Classification:** Medium | **Owner:** Backend Developer
* **Mitigation Strategy:** Apply centralized authentication and role-based route guards mapped to all 4 roles.
* **Preventive Actions:**
  1. Enforce session authentication and salted adaptive password hashing (bcrypt/Argon2) (`NFR-01`).
  2. Enforce server-side RBAC checks scoping Students to own records, Wardens to assigned hostel, Maintenance Staff to assigned complaints, and Admins to system-wide management (`NFR-02`).
  3. Execute full RBAC matrix testing (`TC-AUTH-004`–`008`, `TC-NFR-002`).
* **Required Resources/Support:** Backend Developer, QA Engineer.
* **Expected Outcome:** 100% of unauthorized cross-role and cross-hostel access attempts are denied.

### R-07: Data Loss or Corruption
* **Category:** Operational / Recovery | **P:** 2 | **I:** 5 | **Score:** 10 | **Classification:** Medium | **Owner:** DevOps Engineer
* **Mitigation Strategy:** Automate daily backups and verify restoration procedures prior to Go-Live.
* **Preventive Actions:**
  1. Configure automated daily database backups to separate storage (`NFR-07`, `WBS 1.7.1`).
  2. Conduct a documented restore drill (`TC-NFR-007`) confirming $\text{RPO} \le 24\text{h}$ and $\text{RTO} \le 4\text{h}$.
* **Required Resources/Support:** Backup storage, DevOps Engineer, staging DB.
* **Expected Outcome:** Database recovery is verified within target RPO/RTO bounds.

### R-08: Delayed Complaint Resolution
* **Category:** Operational | **P:** 3 | **I:** 3 | **Score:** 9 | **Classification:** Medium | **Owner:** Business Analyst / QA
* **Mitigation Strategy:** Enforce clear complaint state transitions and role-specific queues for Wardens and Maintenance Staff.
* **Preventive Actions:**
  1. Implement the approved lifecycle (*Submitted → Assigned → In Progress → Resolved*) with timestamps (`FR-11`, `FR-12`).
  2. Provide Wardens a filtered view of unassigned *Submitted* complaints and Maintenance Staff a dedicated assigned queue.
  3. Verify workflow and invalid-transition rejection via `TC-COMP-005`–`008`.
* **Required Resources/Support:** Backend/Frontend Developers, QA Engineer, Warden/Maintenance UAT feedback.
* **Expected Outcome:** Every complaint has clear ownership and visible status from submission to resolution.

### R-09: Schedule Delays on Critical Path
* **Category:** Project Management | **P:** 3 | **I:** 4 | **Score:** 12 | **Classification:** Medium | **Owner:** Project Manager
* **Mitigation Strategy:** Track zero-float critical activities (`A`–`G`, `I`–`K`, `M`–`N`) weekly and preserve float on `H` and `L`.
* **Preventive Actions:**
  1. Review milestone progress (`M1`–`M8`) weekly against the 160-working-day Gantt chart.
  2. Staff `G` (24 days) with a dedicated senior Backend Developer while the second Backend Developer handles `H` (16 days, 8 days float).
  3. Begin QA test-script preparation early during `I` so `J` starts immediately on Day 126.
* **Required Resources/Support:** Project Manager, Gantt/CPM tracking, 2 Backend Developers.
* **Expected Outcome:** Critical-path slippage is detected early before impacting Day 160 closure.

### R-10: Incorrect KLOC Size Estimation
* **Category:** Estimation | **P:** 3 | **I:** 3 | **Score:** 9 | **Classification:** Medium | **Owner:** Project Manager
* **Mitigation Strategy:** Re-evaluate module complexity at design/implementation checkpoints (`M3`, `M5`) while strictly controlling scope.
* **Preventive Actions:**
  1. Enforce [Project_Scope.md](../01_Project_Overview/Project_Scope.md) exclusions so unapproved features do not inflate code size beyond 8.0 KLOC.
  2. Track actual effort against the 666.0 person-day / 30.80 PM baseline at the end of `F` and `G`/`H`.
* **Required Resources/Support:** Project Manager, Technical Leads.
* **Expected Outcome:** Scope creep is prevented and effort variances are caught mid-project.

### R-11: Resource Unavailability
* **Category:** Resource | **P:** 2 | **I:** 4 | **Score:** 8 | **Classification:** Medium | **Owner:** Project Manager
* **Mitigation Strategy:** Maintain cross-familiarity across the 9 contributors and leverage float on non-critical tasks.
* **Preventive Actions:**
  1. Pair Backend Developers on shared standards across `E`–`H` so either can cover critical `G` tasks.
  2. Document all DB schemas, UML diagrams, and test scripts in the repository so handoffs are seamless.
* **Required Resources/Support:** Project Manager, full team documentation discipline.
* **Expected Outcome:** Short-term absence of a contributor does not stall critical-path delivery.

### R-12: Deployment Failure
* **Category:** Deployment / DevOps | **P:** 2 | **I:** 4 | **Score:** 8 | **Classification:** Medium | **Owner:** DevOps Engineer
* **Mitigation Strategy:** Standardize staging-to-production parity and rehearse deployment during `L` (8 days, 17 days float).
* **Preventive Actions:**
  1. Use identical runtime/DB configurations in staging and production (`WBS 1.7.1`).
  2. Execute a staging dry-run deployment and health-check verification before `M` (Day 151).
* **Required Resources/Support:** DevOps Engineer, staging & production servers.
* **Expected Outcome:** Production rollout (`M`) completes smoothly without compromising `NFR-04` ($\ge 99.5\%$).

---

## 6. Risk Management and Contingency Plans (`R-01` to `R-12`)

| Risk ID | Trigger Condition | Immediate Response | Corrective Action | Responsible Role | Escalation Procedure | Recovery / Fallback Approach | Expected Result |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R-01** | Concurrency test or audit detects $>1$ active allocation for a student. | Freeze allocation merge/release; log Critical defect. | Add/fix DB unique constraint and pessimistic/serializable locking; re-run `TC-ALLOC-009`. | Backend / DB Developer | Escalate immediately to PM & QA Lead. | Reconcile any test/duplicate rows and retest concurrency suite. | Duplicate allocations blocked atomically. |
| **R-02** | `occupiedBeds > bedCapacity` detected in test or audit. | Block affected room allocation endpoint; log Critical defect. | Fix atomic capacity check and DB `CHECK` constraint; re-run `TC-ALLOC-008`, `009`. | Backend / DB Developer | Escalate immediately to PM & QA Lead. | Recalculate `occupiedBeds` from active `RoomAllocation` rows. | Bed counts match active allocations 100%. |
| **R-03** | Allocation created for inactive SIS student or without Warden approval. | Revoke invalid test allocation; log High defect. | Enforce workflow state guard and SIS precondition in service layer; re-run `TC-ALLOC-002`, `004`. | Backend Developer | Notify PM & Business Analyst. | Audit recent allocations for valid `Approved` request links. | Only eligible, approved allocations persist. |
| **R-04** | Live/staging SIS endpoint unavailable or returning $>5\%$ errors/timeouts. | Display clear SIS-unavailable notice; halt automated eligibility auto-pass. | Switch to cached/verified SIS snapshot (if authorized) or queue requests; coordinate with SIS Contact. | Backend Developer | Escalate to PM & University SIS Contact. | Keep local records intact; retry when SIS recovers (no external SIS edits). | Zero corrupted records; graceful user notice. |
| **R-05** | FMS returns malformed payload, mismatched ID, or is offline. | Flag fee status as *Unverified/Unavailable* (never `Paid`). | Log payload error, alert FMS Contact, and fix parser if schema changed. | Backend Developer | Escalate to PM & University FMS Contact. | Warden reviews *Unverified* indicator manually per university policy. | Zero false `Paid` statuses; ledger untouched. |
| **R-06** | RBAC test or audit reveals unauthorized cross-role/hostel access. | Disable affected route/feature in staging; log Critical/High defect. | Add missing role/ownership middleware guard; re-run full `TC-NFR-002` matrix. | Backend Developer | Escalate immediately to PM & Security/Infra Rep. | Verify session invalidation and audit access logs. | 100% unauthorized access denied. |
| **R-07** | Daily backup job fails or DB corruption occurs. | Halt writes if corruption suspected; alert DevOps & PM. | Restore from latest verified daily backup ($\le 24\text{h}$ RPO) within 4-hour RTO. | DevOps Engineer | Escalate to PM & Infrastructure Rep. | Verify restored row counts (`120 rooms`, allocations) before resuming. | Service restored within $\text{RTO} \le 4\text{h}$. |
| **R-08** | Complaints remain `Submitted`/`Assigned` past review thresholds. | Alert Hostel Warden / QA Lead to inspect queue bottleneck. | Adjust Warden queue filters/notifications or reassign workload among Maintenance Staff. | Business Analyst / QA | Report to PM if workflow defect exists. | Manual Warden triage of overdue items while UI/filter fix deploys. | Timely complaint visibility & resolution. |
| **R-09** | Critical-path task (`G`, `I`, `J`, `K`) slips $>2$ days behind schedule. | Convene schedule recovery review with PM and Technical Leads. | Reallocate second Backend Dev from `H` (8d float) to `G`, or overlap UAT prep during `J`. | Project Manager | Escalate to University Management/Sponsor if M7 slips. | Re-baseline non-critical tasks while protecting core `FR-01`–`FR-12`. | Day 160 Go-Live/Closure preserved. |
| **R-10** | Actual module effort exceeds planned 30.80 PM / 666.0 person-days by $>10\%$. | Freeze non-essential UI polish; audit module scope against SRS. | Re-verify scope exclusions (`Project_Scope.md`) and rebalance FTEs within 9-contributor pool. | Project Manager | Escalate to University Management if extra effort needed. | Prioritize `Must Have` MoSCoW requirements first. | Core requirements delivered within budget/time. |
| **R-11** | Key contributor unavailable during critical-path activity. | Reassign urgent tasks to paired contributor (e.g., second Backend Dev). | Shift non-critical work (`H`, `L`) using available float (8d / 17d) to cover critical gap. | Project Manager | Notify affected phase leads and Sponsor if prolonged. | Cross-train using documented UML/SRS and Git branches. | Critical-path momentum maintained. |
| **R-12** | Production deployment fails health checks during `M`. | Abort rollout immediately; trigger rollback procedure. | Roll back to previous stable state, diagnose env mismatch in staging, and re-test. | DevOps Engineer | Escalate to PM & Infrastructure Rep. | Re-schedule rollout within remaining buffer before `N` (Day 156–160). | Production stability & `NFR-04` protected. |

---

## 7. Residual Risk Assessment

No risk can be completely eliminated. After applying the preventive mitigations above, the remaining **residual risk** is evaluated qualitatively:

| Risk ID | Residual Exposure (Qualitative) | Acceptable? | Further Monitoring / Escalation |
| :---: | :--- | :---: | :--- |
| **R-01, R-02** | **Low** — DB unique/check constraints + atomic locking make duplicates/overruns unlikely, though edge-case concurrency bugs remain possible until tested. | Yes (after QA) | Must pass `TC-ALLOC-009` and `TC-NFR-005`; escalate any failure immediately. |
| **R-03, R-06** | **Low** — Server-side RBAC and SIS/Warden state guards reduce exposure; misconfigured new routes remain a minor risk. | Yes | Re-verify `TC-NFR-002` on every major release. |
| **R-04, R-05** | **Medium** — SmartHostel cannot control external SIS or FMS uptime; local data corruption is prevented, but live lookups still depend on external availability. | Yes (with fallback) | Continuous integration monitoring; escalate prolonged external outages. |
| **R-07, R-12** | **Low** — Daily backups and staging parity minimize downtime, though hardware/network faults remain possible. | Yes | Weekly backup-log check and pre-rollout staging sign-off. |
| **R-08, R-09, R-10, R-11** | **Low–Medium** — Schedule float (`H`: 8d, `L`: 17d) and scope discipline buffer minor slips, though severe multi-week delays remain possible. | Yes | Weekly critical-path and effort tracking against 160-day / 666-PD plan. |

---

## 8. Risk Ownership

Project delivery risks are managed by the **project team**, whereas the four **SmartHostel user roles** (Students, Wardens, Administrators, Maintenance Staff) operate the deployed application:
* **Project Manager:** Overall risk governance, schedule/effort/resource risks (`R-09`–`R-11`), and escalations.
* **Risk Owners (Backend/DB Dev, DevOps, BA/QA, PM):** Execute assigned mitigation and monitoring actions and report trigger conditions.
* **Development Team (Backend, Frontend, DB):** Implement technical controls (`R-01`–`R-06`) and fix triggered defects.
* **QA / Test Lead:** Verify mitigation effectiveness via `Test_Cases_and_Test_Data.md` (concurrency, RBAC, fee validation).
* **Business Analyst:** Align workflow and complaint-tracking mitigations (`R-08`) with SRS acceptance criteria.
* **University IT / SIS & FMS Contacts:** Coordinate external interface availability and schema changes (`R-04`, `R-05`).
* **Security / Infrastructure Representative:** Advise on campus hosting, RBAC compliance, and backup storage (`R-06`, `R-07`, `R-12`).

---

## 9. Risk Escalation

*(Note: Escalation timelines below are proposed academic project-management assumptions, not a confirmed university policy.)*

### 9.1 Escalation Triggers
A risk must be escalated immediately when:
1. A new **Critical** risk (score 15–25) is identified, or an existing risk's score increases into the High band.
2. A risk threatens a **zero-float critical-path activity** (`A`–`G`, `I`–`K`, `M`–`N`) or mandatory Case Study No. 167 requirement.
3. A **security or data-integrity threat** (`R-01`, `R-02`, `R-06`, `R-07`) is triggered.
4. An **external SIS/FMS outage** (`R-04`, `R-05`) blocks testing or operations beyond the team's control.
5. Resolution exceeds the assigned Risk Owner's authority or resources.

### 9.2 Escalation Path
**Risk Owner** → **Project Manager** *(within 1 working day of trigger)* → **University Management / Project Sponsor & External IT Contacts (SIS/FMS)** *(when schedule, scope, or external university infrastructure is affected)*.
