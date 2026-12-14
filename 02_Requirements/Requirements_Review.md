# Requirements Review: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 2 – Requirements Engineering  
**Status:** Complete (Historical Phase 2 Review — Phases 3–7 subsequently completed)  

---

## 1. Purpose

This document summarizes the verification of Phase 2 deliverables ([Software_Requirements_Specification.md](./Software_Requirements_Specification.md) and [Requirements_Traceability_Matrix.md](./Requirements_Traceability_Matrix.md)) against **Case Study No. 167** and the approved **Phase 1** foundation.

---

## 2. Requirements Verification Checklist

| Verification Criterion | Result | Verification Notes |
| :--- | :---: | :--- |
| **Exactly 12 Functional Requirements** | Passed | `FR-01` through `FR-12` are defined; no `FR-13` or extra requirements exist. |
| **Exactly 8 Non-Functional Requirements** | Passed | `NFR-01` through `NFR-08` are defined; no extra NFR IDs exist. |
| **All Four User Roles Addressed** | Passed | Students (`FR-01`, `FR-02`, `FR-05`, `FR-09`, `FR-10`, `FR-11`), Wardens (`FR-06`, `FR-08`, `FR-09`, `FR-10`, `FR-12`), Administrators (`FR-02`, `FR-03`, `FR-04`, `FR-08`, `FR-09`), and Maintenance Staff (`FR-12`) are all covered, plus `NFR-02` and `NFR-06`. |
| **Both External Integrations Addressed** | Passed | University SIS integration (`FR-02`, `NFR-08`) and University Fee Management System integration (`FR-09`, `NFR-08`) are specified without SmartHostel collecting payments, editing invoices, or modifying financial ledgers. |
| **Fee Validation Explicitly Testable** | Passed | `FR-09` (`AC-FR09-1`–`AC-FR09-4`) verifies Student ID matching, recognized statuses (`Paid`, `Pending`, `Overdue`), and non-`Paid` handling for missing/invalid/unavailable data; `FR-06` (`AC-FR06-4`) verifies Warden visibility of the latest verified fee status during allocation review. |
| **Access Control Is Measurable** | Passed | `NFR-02` specifies 100% of protected functions mapped to the 4 roles and 100% denial of unauthorized cross-role access attempts. |
| **Data Availability Is Measurable** | Passed | `NFR-04` consistently defines availability as $\ge$ 99.5% over Scheduled Service Minutes (Total Monthly Minutes minus pre-announced scheduled maintenance) using unplanned downtime within that scheduled service period, supported by `NFR-07` (daily backups, RPO $\le$ 24h, RTO $\le$ 4h). |
| **All Requirements Have Acceptance Criteria** | Passed | All 12 FRs (`AC-FR01-*` to `AC-FR12-*`) and all 8 NFRs (`AC-NFR01-*` to `AC-NFR08-*`) include testable acceptance criteria and verification methods. |
| **All Requirements Are Traceable** | Passed | All 20 requirements are mapped in `Requirements_Traceability_Matrix.md` to Objectives `OBJ-1`–`OBJ-8` with zero orphan requirements. |
| **Consistent with Phase 1 Baseline** | Passed | Preserves 4 hostels (H1–H4), 120 rooms (20 Single, 60 Double, 40 Triple), 260 beds, 4 roles, external boundaries, and scope exclusions. |
| **Phase 2 Boundary Respected** | Passed | No UML diagrams, architecture design, COCOMO, WBS/Gantt, test execution, defect logs, risk register, or application code were created. |

---

## 3. Proposed Academic Targets vs. Case Study Facts

* **From Case Study No. 167:** Problem statement, 4 user roles, SIS and Fee Management System integrations, and requirement counts (12 FRs, 8 NFRs).
* **Proposed Academic Targets (Not University-Supplied Facts):**
  * **Performance (`NFR-03`):** $\ge$ 95% of requests $\le$ 3 seconds under up to 100 concurrent users.
  * **Availability (`NFR-04`):** $\ge$ 99.5% monthly availability excluding scheduled maintenance.
  * **Usability (`NFR-06`):** $\ge$ 90% unassisted task completion across representative role users.
  * **Backup & Recovery (`NFR-07`):** Daily backups, RPO $\le$ 24 hours, RTO $\le$ 4 hours.

---

## 4. Phase History Note

Phase 2 is complete (this review was recorded at Phase 2 completion; Phases 3–7 have since been completed).
