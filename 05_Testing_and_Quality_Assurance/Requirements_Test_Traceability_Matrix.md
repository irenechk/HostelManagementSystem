# Requirements Test Traceability Matrix: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 5 – Testing and Quality Assurance  

---

## 1. Purpose

This matrix maps all **12 Functional Requirements (`FR-01`–`FR-12`)** and **8 Non-Functional Requirements (`NFR-01`–`NFR-08`)** from [Software_Requirements_Specification.md](../02_Requirements/Software_Requirements_Specification.md) to their designed test cases in [Test_Cases_and_Test_Data.md](./Test_Cases_and_Test_Data.md).

---

## 2. Requirements-to-Test Traceability Matrix

| Req ID | Requirement Description | Related Test Case IDs | Testing Type | Expected Coverage | Verification Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-01** | User authentication and login | `TC-AUTH-001`, `TC-AUTH-002`, `TC-AUTH-003`, `TC-AUTH-004` | Functional, Negative, Security | Valid/invalid logins & unauthenticated denial | Not Executed (Requires Implementation) |
| **FR-02** | Student info management & SIS integration | `TC-ALLOC-002`, `TC-ALLOC-003` | Integration, Negative | Active/inactive/missing SIS verification | Not Executed (Requires Implementation) |
| **FR-03** | Hostel management | `TC-ROOM-001` | Functional | Hostel creation & Warden assignment | Not Executed (Requires Implementation) |
| **FR-04** | Room management | `TC-ROOM-002`, `TC-ROOM-003` | Functional, Boundary, Negative | Room types/capacities & capacity-reduction block | Not Executed (Requires Implementation) |
| **FR-05** | Student accommodation requests | `TC-ALLOC-001`, `TC-ALLOC-002`, `TC-ALLOC-004` | Functional, Negative | Eligible request submission & Pending queue | Not Executed (Requires Implementation) |
| **FR-06** | Warden approval/rejection of requests | `TC-ALLOC-004`, `TC-ALLOC-005`, `TC-ALLOC-006`, `TC-FEE-002`, `TC-FEE-003` | Functional | Mandatory Warden decision & fee visibility | Not Executed (Requires Implementation) |
| **FR-07** | Prevention of duplicate active allocations & overruns | `TC-ALLOC-007`, `TC-ALLOC-008`, `TC-ALLOC-009` | Negative, Boundary, Concurrency | Duplicate block, full room block, concurrent final bed | Not Executed (Requires Implementation) |
| **FR-08** | Room availability & occupancy tracking | `TC-ALLOC-006`, `TC-ALLOC-010` | Functional | Bed count updates on allocation & vacating | Not Executed (Requires Implementation) |
| **FR-09** | Hostel fee validation & status tracking | `TC-FEE-001` to `TC-FEE-008` | Functional, Integration, Negative, Equivalence | `Paid`/`Pending`/`Overdue`, missing/malformed/mismatched/offline fallback, no ledger edit | Not Executed (Requires Implementation) |
| **FR-10** | Visitor registration & entry/exit tracking | `TC-VIS-001` to `TC-VIS-007` | Functional, Boundary, Negative, Security | Valid link, invalid resident, entry/exit timestamps, access control | Not Executed (Requires Implementation) |
| **FR-11** | Complaint registration & tracking | `TC-COMP-001`, `TC-COMP-002`, `TC-COMP-003`, `TC-COMP-004`, `TC-COMP-009` | Functional, Negative, Security | Submission, own tracking, cross-student denial | Not Executed (Requires Implementation) |
| **FR-12** | Complaint assignment & resolution | `TC-AUTH-007`, `TC-COMP-004` to `TC-COMP-008` | Functional, Negative, Security | Assignment, progress/resolution, invalid transition | Not Executed (Requires Implementation) |
| **NFR-01** | Security and authentication | `TC-AUTH-004`, `TC-NFR-001` | Security, Inspection | Salted adaptive hashing & auth enforcement | Not Executed (Requires Implementation) |
| **NFR-02** | Role-Based Access Control | `TC-AUTH-005` to `TC-AUTH-008`, `TC-VIS-007`, `TC-COMP-003`, `TC-NFR-002` | Security & RBAC | 4-role permission matrix & 100% unauthorized denial | Not Executed (Requires Implementation) |
| **NFR-03** | Performance ($\ge 95\%$ $\le 3$s @ 100 users) | `TC-NFR-003` | Performance / Load | 95th-percentile response time under load | Not Executed (Requires Implementation) |
| **NFR-04** | Availability ($\ge 99.5\%$ scheduled service min) | `TC-NFR-004` | Analysis, Inspection | Monthly uptime formula over scheduled service min | Not Executed (Requires Deployment & Logs) |
| **NFR-05** | Reliability & data integrity | `TC-ALLOC-009`, `TC-NFR-005` | Concurrency, Data Integrity | 0 duplicate allocations & 0 capacity overruns | Not Executed (Requires Implementation) |
| **NFR-06** | Usability & accessibility ($\ge 90\%$ completion) | `TC-NFR-006` | Usability, Demonstration | Unassisted core task completion across 4 roles | Not Executed (Requires Implemented UI) |
| **NFR-07** | Backup & recovery (RPO $\le 24$h, RTO $\le 4$h) | `TC-NFR-007` | Inspection, Recovery Drill | Daily backup verification & restore drill | Not Executed (Requires Staging/Prod DB) |
| **NFR-08** | Interoperability & integration resilience | `TC-FEE-007`, `TC-NFR-008` | Integration, Negative | Graceful SIS/FMS failure handling, 0 local corruption | Not Executed (Requires Implementation) |

---

## 3. Coverage Summary

$$\text{Requirement Test Design Coverage} = \left( \frac{20}{20} \right) \times 100 = \mathbf{100\%}$$

* **Functional Requirements Covered:** 12 / 12 (`FR-01`–`FR-12`)
* **Non-Functional Requirements Covered:** 8 / 8 (`NFR-01`–`NFR-08`)
* **Test Design Coverage:** **100%** (53 designed test cases)
* **Actual Execution Coverage:** **0%** (**0 / 53 executed** — SmartHostel has not yet been implemented, so no tests have passed or failed).
