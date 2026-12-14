# Requirements Traceability Matrix (RTM): SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 2 – Requirements Engineering  

---

## 1. Purpose

This Requirements Traceability Matrix (RTM) maps all **12 Functional Requirements (FR-01 to FR-12)** and **8 Non-Functional Requirements (NFR-01 to NFR-08)** defined in [Software_Requirements_Specification.md](./Software_Requirements_Specification.md) to their corresponding Project Objectives in [Project_Charter.md](../01_Project_Overview/Project_Charter.md), SmartHostel system modules, verification methods, and acceptance criteria.

---

## 2. Project Objectives Reference

For clarity, the eight objectives from [Project_Charter.md](../01_Project_Overview/Project_Charter.md) (Section 4) are referenced as:
* **OBJ-1:** Centralized Hostel Management
* **OBJ-2:** Accurate Room Allocation
* **OBJ-3:** Prevention of Duplicate Active Allocations
* **OBJ-4:** Improved Occupancy Tracking
* **OBJ-5:** Efficient Complaint Tracking
* **OBJ-6:** Organized Visitor Registration
* **OBJ-7:** Hostel Fee Tracking
* **OBJ-8:** Role-Based Access Control

---

## 3. Complete FR / NFR Traceability Matrix

| Req ID | Requirement Description | Type | Related Project Objective | Relevant System Module | Verification Method | Acceptance Criteria Reference |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **FR-01** | Authenticate users and establish role-specific sessions for Students, Wardens, Administrators, and Maintenance Staff. | Functional | OBJ-8: Role-Based Access Control | Reporting & Access Control | Test | AC-FR01-1, AC-FR01-2, AC-FR01-3, AC-FR01-4 |
| **FR-02** | Retrieve and synchronize student identity and active enrollment records from the University SIS and maintain hostel student profiles. | Functional | OBJ-1: Centralized Hostel Management; OBJ-2: Accurate Room Allocation | Student & Hostel Record Management | Test and Demonstration | AC-FR02-1, AC-FR02-2, AC-FR02-3 |
| **FR-03** | Allow Administrators to create, view, update, and manage hostel records and assign wardens. | Functional | OBJ-1: Centralized Hostel Management | Student & Hostel Record Management | Test | AC-FR03-1, AC-FR03-2, AC-FR03-3 |
| **FR-04** | Allow Administrators to create, view, update, and manage room records with room type and bed capacity. | Functional | OBJ-1: Centralized Hostel Management; OBJ-4: Improved Occupancy Tracking | Student & Hostel Record Management | Test | AC-FR04-1, AC-FR04-2, AC-FR04-3 |
| **FR-05** | Allow eligible SIS-active students to submit accommodation requests and view request status. | Functional | OBJ-2: Accurate Room Allocation | Room Allocation & Occupancy Tracking | Test | AC-FR05-1, AC-FR05-2, AC-FR05-3 |
| **FR-06** | Allow Wardens to review pending accommodation requests (with latest verified fee status visibility) and approve or reject them. | Functional | OBJ-2: Accurate Room Allocation | Room Allocation & Occupancy Tracking | Test and Demonstration | AC-FR06-1, AC-FR06-2, AC-FR06-3, AC-FR06-4 |
| **FR-07** | Prevent any student from holding more than one active allocation and prevent exceeding room bed capacity. | Functional | OBJ-3: Prevention of Duplicate Active Allocations | Room Allocation & Occupancy Tracking | Test | AC-FR07-1, AC-FR07-2, AC-FR07-3 |
| **FR-08** | Automatically update room occupancy upon allocation or vacating and provide real-time occupancy reports. | Functional | OBJ-4: Improved Occupancy Tracking | Room Allocation & Occupancy Tracking; Reporting & Access Control | Test and Inspection | AC-FR08-1, AC-FR08-2, AC-FR08-3 |
| **FR-09** | Retrieve, validate (Student ID match, recognized status, non-Paid fallback), and display hostel fee statuses from the University FMS without processing payments. | Functional | OBJ-7: Hostel Fee Tracking | Hostel Fee Status Tracking | Test and Inspection | AC-FR09-1, AC-FR09-2, AC-FR09-3, AC-FR09-4 |
| **FR-10** | Record visitor registrations linked to resident students with entry/exit timestamps and Warden monitoring. | Functional | OBJ-6: Organized Visitor Registration | Visitor Registration & Logs | Test | AC-FR10-1, AC-FR10-2, AC-FR10-3 |
| **FR-11** | Allow resident students to submit maintenance complaints and track status through resolution. | Functional | OBJ-5: Efficient Complaint Tracking | Complaint & Maintenance Management | Test | AC-FR11-1, AC-FR11-2, AC-FR11-3 |
| **FR-12** | Allow Wardens to assign complaints to Maintenance Staff and Maintenance Staff to update progress and record resolution. | Functional | OBJ-5: Efficient Complaint Tracking | Complaint & Maintenance Management | Test and Demonstration | AC-FR12-1, AC-FR12-2, AC-FR12-3 |
| **NFR-01** | Require authenticated access for all protected functions and hash passwords with a salted adaptive algorithm. | Non-Functional | OBJ-8: Role-Based Access Control | Reporting & Access Control | Test and Inspection | AC-NFR01-1, AC-NFR01-2 |
| **NFR-02** | Enforce explicit RBAC permissions across all 4 roles and deny 100% of unauthorized access attempts. | Non-Functional | OBJ-8: Role-Based Access Control | Reporting & Access Control | Test and Inspection | AC-NFR02-1, AC-NFR02-2 |
| **NFR-03** | Complete $\ge$ 95% of standard user requests within 3 seconds under up to 100 concurrent users. | Non-Functional | OBJ-1: Centralized Hostel Management | All System Modules | Test (Load/Performance Testing) | AC-NFR03-1 |
| **NFR-04** | Maintain $\ge$ 99.5% monthly operational and data availability within scheduled service minutes (excluding pre-announced scheduled maintenance). | Non-Functional | OBJ-1: Centralized Hostel Management; OBJ-4: Improved Occupancy Tracking | All System Modules | Analysis and Inspection | AC-NFR04-1, AC-NFR04-2 |
| **NFR-05** | Preserve transactional/referential integrity with zero duplicate active allocations and zero capacity overruns. | Non-Functional | OBJ-3: Prevention of Duplicate Active Allocations; OBJ-4: Improved Occupancy Tracking | Room Allocation & Occupancy Tracking | Test and Inspection | AC-NFR05-1, AC-NFR05-2 |
| **NFR-06** | Provide role-tailored interfaces with clear navigation, validation, and $\ge$ 90% unassisted task completion. | Non-Functional | OBJ-1: Centralized Hostel Management; OBJ-8: Role-Based Access Control | All System Modules | Demonstration and Test | AC-NFR06-1, AC-NFR06-2 |
| **NFR-07** | Perform daily automated backups supporting RPO $\le$ 24 hours and RTO $\le$ 4 hours. | Non-Functional | OBJ-1: Centralized Hostel Management | Student & Hostel Record Management | Inspection and Demonstration | AC-NFR07-1, AC-NFR07-2 |
| **NFR-08** | Exchange student/fee data with SIS and FMS while handling integration failures without corrupting local records. | Non-Functional | OBJ-1: Centralized Hostel Management; OBJ-7: Hostel Fee Tracking | Student & Hostel Record Management; Hostel Fee Status Tracking | Test | AC-NFR08-1, AC-NFR08-2 |

---

## 4. Traceability Summary

* **Total Functional Requirements Traced:** 12 (`FR-01` to `FR-12`)
* **Total Non-Functional Requirements Traced:** 8 (`NFR-01` to `NFR-08`)
* **Total Requirements Traced:** 20
* **Project Objectives Covered:** All 8 (`OBJ-1` through `OBJ-8`)
* **Orphan Requirements:** 0
