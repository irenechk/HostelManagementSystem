# Software Test Plan: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 5 – Testing and Quality Assurance  

---

## 1. Introduction

### 1.1 Purpose
This Software Test Plan defines the testing strategy, scope, levels, types, proposed environment, roles, entry/exit criteria, and defect management process for **SmartHostel**.

### 1.2 System Under Test
SmartHostel is a centralized web-based university hostel management system supporting four user roles (**Student**, **Warden**, **Administrator**, **Maintenance Staff**) across an approved academic baseline of **4 hostels (`H1`–`H4`), 120 rooms, and 260 beds**, integrating externally with the **University Student Information System (SIS)** and **University Fee Management System (FMS)**.

### 1.3 Testing Limitations
SmartHostel has **not yet been implemented**. All test cases, environments, and procedures in Phase 5 are **designed for future execution**; no tests have been run and no test results exist.

---

## 2. Testing Objectives

Testing is designed to verify:
1. **Functional Correctness:** All 12 functional requirements (`FR-01`–`FR-12`) operate as specified in the SRS.
2. **Room Allocation Integrity:** Allocations require Warden approval and SIS-active student eligibility (`FR-02`, `FR-05`, `FR-06`).
3. **Duplicate Allocation Prevention:** No student can hold more than one active room allocation (`FR-07`, `NFR-05`).
4. **Room Capacity Enforcement:** Active occupants never exceed configured room capacity (1, 2, or 3 beds), including under concurrent requests (`FR-04`, `FR-07`, `NFR-05`).
5. **Fee-Status Validation:** Fee records from the FMS are validated for Student ID and recognized status (`Paid`, `Pending`, `Overdue`), and missing/invalid data is never treated as `Paid` (`FR-09`).
6. **Visitor Registration Accuracy:** Visitor entries/exits are linked to active residents with valid timestamps (`FR-10`).
7. **Complaint Tracking:** Complaints follow the approved lifecycle (*Submitted → Assigned → In Progress → Resolved*) across Student, Warden, and Maintenance Staff (`FR-11`, `FR-12`).
8. **Authentication & RBAC:** Protected functions require login and enforce strict 4-role access boundaries (`FR-01`, `NFR-01`, `NFR-02`).
9. **Data Integrity, Performance & Reliability:** Concurrent consistency, 95% of requests $\le 3$s at 100 concurrent users (`NFR-03`), $\ge 99.5\%$ availability (`NFR-04`), and daily backup/recovery (`NFR-07`).

---

## 3. Testing Scope

| In Scope | Out of Scope |
| :--- | :--- |
| All 12 Functional Requirements (`FR-01`–`FR-12`) and 8 Non-Functional Requirements (`NFR-01`–`NFR-08`) | Actual financial payment processing or payment gateway testing |
| Internal workflows (requests, approvals, occupancy, visitors, complaints) | Modifying or testing internal code of the external University SIS or FMS |
| SmartHostel's integration handling with mocked/staging SIS and FMS endpoints | Out-of-scope modules (payroll, exams, library, academic attendance, transport, cafeteria, AI allocation, biometrics, mobile apps) |
| Role-based access control across Student, Warden, Administrator, and Maintenance Staff | — |

---

## 4. Testing Levels

1. **Unit Testing:** Verifies individual functions and constraints (e.g., `FeeStatus.validateRecord()`, password hashing, room capacity check logic).
2. **Integration Testing:** Verifies interactions between SmartHostel services, the database (transactional locking), and mock/staging SIS and FMS interfaces (`FR-02`, `FR-09`, `NFR-08`).
3. **System Testing:** Verifies end-to-end workflows across the integrated application, including RBAC, concurrency, and performance targets (`NFR-01`–`NFR-07`).
4. **User Acceptance Testing (UAT):** Representative users from the four SmartHostel roles validate operational workflows against acceptance criteria prior to rollout.

---

## 5. Testing Types

| Testing Type | Application to SmartHostel |
| :--- | :--- |
| **Functional Testing** | Verifies core flows: login, accommodation requests, Warden approval/rejection, visitor logs, and complaint resolution. |
| **Negative Testing** | Verifies rejection of invalid logins, inactive SIS students, duplicate allocations, invalid complaint transitions, and malformed FMS responses. |
| **Boundary Value Testing** | Tests room capacities at exact limits (1/1 Single, 2/2 Double, 3/3 Triple) and exit timestamps equal to or before entry timestamps. |
| **Equivalence Partitioning** | Tests recognized fee statuses (`Paid`, `Pending`, `Overdue`) versus invalid/missing status partitions. |
| **Integration Testing** | Verifies SIS eligibility lookup and FMS status retrieval, including timeout and error handling. |
| **Security & RBAC Testing** | Verifies unauthenticated denial, salted password hashing, and cross-role/cross-hostel access restrictions. |
| **Performance Testing** | Evaluates response times ($\ge 95\%$ within 3 seconds) under 100 concurrent simulated users (`NFR-03`). |
| **Data Integrity & Concurrency** | Simulates simultaneous Warden approvals for the same student or last available bed (`NFR-05`). |
| **Usability Testing** | Evaluates unassisted task completion ($\ge 90\%$) across representative users of all 4 roles (`NFR-06`). |
| **Regression Testing** | Re-runs critical test suites after defect fixes to confirm no unintended side effects. |

---

## 6. Proposed Testing Environment

*(Note: This environment is proposed for Phase 6/implementation readiness and is not yet configured.)*

* **Application Server:** Dedicated staging web server running the SmartHostel build.
* **Test Database:** Isolated relational database seeded with the 4-hostel / 120-room / 260-bed baseline and resettable snapshots.
* **Test Accounts:** Fictional test accounts for Student, Warden (`H1`–`H4`), Administrator, and Maintenance Staff.
* **External Service Mocks:** Mock SIS service and Mock Fee Management service capable of simulating valid responses, mismatched IDs, malformed payloads, and timeouts.
* **Client Environment:** Standard desktop web browsers.
* **Tracking:** [Defect_Log.md](./Defect_Log.md) for recording execution findings.

---

## 7. Entry and Exit Criteria

| Stage | Entry Criteria | Exit Criteria |
| :--- | :--- | :--- |
| **Unit & Integration** | Code module implemented; unit/mock stubs ready | All unit/integration tests executed; 0 Critical/High open defects |
| **System Testing** | Feature-complete staging build deployed; test data seeded | 100% of planned system test cases executed; NFR targets verified; 0 Critical/High open defects |
| **UAT** | System testing exit criteria met; representative role users available | UAT scenarios completed; stakeholder sign-off obtained |

---

## 8. Roles and Responsibilities

* **QA Lead / Test Manager:** Owns test plan, coordinates test schedule, reviews traceability and exit criteria.
* **Test Engineer:** Authors and executes test cases, logs defects, performs retesting and regression.
* **Developers (Backend / Frontend / DB):** Fix assigned defects, write unit tests, maintain test environments.
* **Business Analyst:** Clarifies SRS acceptance criteria and supports UAT.
* **Project Manager:** Tracks QA schedule (`J`, `K`) and approves release readiness.
* **SmartHostel Stakeholders (UAT Representatives):** Students, Wardens, Administrators, and Maintenance Staff validate usability and workflow accuracy during UAT.

---

## 9. Defect Management Process

```mermaid
flowchart LR
    New["1. Identified & Logged (New)"] --> Triage["2. Severity & Priority Assigned"]
    Triage --> Assigned["3. Assigned to Developer"]
    Assigned --> Fixed["4. Fixed & Ready for Retest"]
    Fixed --> Retest{"5. Retest & Regression Pass?"}
    Retest -->|No| Assigned
    Retest -->|Yes| Closed["6. Closed"]
```

*Figure 1: Proposed Defect Lifecycle — Tracks every defect from identification through triage, fix, retest/regression verification, and closure.*

---

## 10. Test Completion Criteria

Testing will be considered complete only when the application is implemented, all planned test cases in [Test_Cases_and_Test_Data.md](./Test_Cases_and_Test_Data.md) have been executed, 100% of `FR-01`–`FR-12` and `NFR-01`–`NFR-08` are verified, and all Critical/High defects are closed.
