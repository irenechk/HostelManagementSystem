# Testing and QA Summary: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 5 – Testing and Quality Assurance  
**Status:** Design Complete — Not Yet Executed (Awaiting Application Implementation)  

---

## 1. Overview

Phase 5 establishes the Testing and Quality Assurance documentation for **SmartHostel**, aligned with Case Study No. 167 and the approved Phase 1–4 baseline.

* **Designed (Complete):** Test strategy, testing environment specification, **53 structured test cases**, fictional test data, requirements-to-test traceability matrix, and defect log template.
* **Not Executed:** No software tests have been executed because the SmartHostel application has not yet been implemented.

---

## 2. Summary of Deliverables

| Deliverable | File | Summary |
| :--- | :--- | :--- |
| **Software Test Plan** | [Software_Test_Plan.md](./Software_Test_Plan.md) | Objectives, scope, 4 testing levels, 10 testing types, proposed staging/mock environment, entry/exit criteria, roles, and defect lifecycle. |
| **Test Cases & Test Data** | [Test_Cases_and_Test_Data.md](./Test_Cases_and_Test_Data.md) | **53 test cases** (`TC-AUTH-001`–`008`, `TC-ROOM-001`–`003`, `TC-ALLOC-001`–`010`, `TC-FEE-001`–`008`, `TC-VIS-001`–`007`, `TC-COMP-001`–`009`, `TC-NFR-001`–`008`) + fictional test data. |
| **Requirements Test Traceability Matrix** | [Requirements_Test_Traceability_Matrix.md](./Requirements_Test_Traceability_Matrix.md) | Maps all 12 FRs and 8 NFRs to test cases (**100% test design coverage**, **0% execution coverage**). |
| **Defect Log** | [Defect_Log.md](./Defect_Log.md) | Severity/priority definitions and empty defect log ready for execution findings (0 fabricated defects). |

---

## 3. Coverage & Execution Status

* **Functional Requirements Covered:** 12 / 12 (`FR-01`–`FR-12`) — including duplicate allocation concurrency, room capacity enforcement, fee-status validation (and non-`Paid` fallback), visitor entry/exit, and complaint lifecycle.
* **Non-Functional Requirements Covered:** 8 / 8 (`NFR-01`–`NFR-08`) — preserving all measurable targets (RBAC 100% denial, P95 $\le 3$s @ 100 users, $\ge 99.5\%$ availability, 0 duplicates/overruns, $\ge 90\%$ usability, daily backups RPO 24h / RTO 4h).
* **Current Execution Status:** **0 / 53 executed** (`Status = Not Executed`).

---

## 4. Prerequisites Before Execution & Limitations

Before test execution can begin:
1. Application backend, frontend, and relational database must be implemented (`WBS 1.5.1`–`1.5.5`).
2. Staging environment, fictional seed scripts, and Mock SIS / Mock FMS services must be deployed.
3. **Limitation:** Runtime NFRs (`NFR-03`, `NFR-04`, `NFR-06`, `NFR-07`) cannot be verified until a working build and staging/production logs exist.
4. **Risk Management (Phase 6 Complete):** The separate **RMMM Plan** required by Case Study No. 167 has been completed in [06_Risk_Management/](../06_Risk_Management/) (`Risk_Mitigation_Monitoring_and_Management_Plan.md`, `Risk_Monitoring_and_Control_Plan.md`, and `Risk_Management_Summary.md`), while actual mitigation execution and test execution remain pending application implementation.
