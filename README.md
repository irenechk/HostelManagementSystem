# SmartHostel – University Hostel and Accommodation Management System

**Course:** Software Engineering & Project Management  
**Case Study Number:** 167  

---

## 1. Overview

**SmartHostel** is a university software engineering project designed to centralize residential hostel operations into a single integrated system. It replaces separate, manual record-keeping across hostels with a structured platform for managing student accommodation, room occupancy, visitor logs, maintenance complaints, and hostel fee status tracking.

### Why This Project Is Being Developed

University hostels currently maintain separate records for room assignments, student details, visitor entries, complaints, and fee payments. Managing these records manually across multiple hostels creates operational delays and inconsistencies that affect both students and hostel staff.

### Problems Addressed

* **Duplicate room assignments:** Lack of centralized checks allows the same bed or student to be recorded in multiple active allocations.
* **Delayed complaint resolution:** Manual complaint logging makes it difficult to track repair progress and assign accountability.
* **Difficulty tracking hostel occupancy:** Determining vacant beds and total occupancy across hostels requires manual counting.
* **Fragmented records:** Student, visitor, and fee records are stored separately, making verification slow and error-prone.

---

## 2. Major System Modules

Based on Case Study No. 167, SmartHostel covers the following core modules:

1. **Student & Hostel Record Management:** Maintaining hostel-specific student profiles, hostel blocks, room types, and bed capacities.
2. **Room Allocation & Occupancy Tracking:** Handling accommodation requests, warden approvals, duplicate-allocation prevention, and real-time occupancy updates.
3. **Hostel Fee Status Tracking:** Displaying and verifying student hostel fee payment statuses synchronized with the external University Fee Management System.
4. **Visitor Registration & Logs:** Recording visitor details, entry/exit timestamps, and links to resident students.
5. **Complaint & Maintenance Management:** Allowing students to submit complaints, wardens to review and assign them, and maintenance staff to update resolution progress.
6. **Reporting & Access Control:** Enforcing role-based access and generating occupancy and management reports.

---

## 3. User Roles

SmartHostel supports four distinct user roles:

| Role | Primary Responsibilities |
| :--- | :--- |
| **Students** | View hostel information, submit accommodation requests, view room allocations, check fee status, register visitors as permitted, and submit/track complaints. |
| **Wardens** | Review accommodation requests, approve or reject room allocations, monitor hostel occupancy, monitor visitor records, and review/assign complaints. |
| **Administrators** | Manage student, hostel, and room records; manage user accounts and permissions; monitor fee records; and view overall management reports. |
| **Maintenance Staff** | View assigned maintenance complaints, update work progress, and record complaint resolution. |

---

## 4. Original Case Study

The original project brief (**Case Study No. 167**) is preserved inside the project package at:
* [`docs_and_references/smpm cs.pdf`](./docs_and_references/smpm%20cs.pdf)

---

## 5. Project Folder Organization

Documentation is organized by software engineering lifecycle phase. Documentation is organized into seven folders, each corresponding to a completed project documentation phase.

| Folder | Purpose | Status |
| :--- | :--- | :--- |
| [`01_Project_Overview/`](./01_Project_Overview/) | Project charter, scope, assumptions, stakeholders, user access, system integrations, workflow, and foundation review. | **Active (Complete)** |
| [`02_Requirements/`](./02_Requirements/) | Software Requirements Specification (12 FRs, 8 NFRs), Requirements Traceability Matrix, and Phase 2 review. | **Active (Complete)** |
| [`03_System_Design/`](./03_System_Design/) | UML diagrams (Use Case, Class, Room Allocation Activity, and Room Allocation Sequence) and System Design Review. | **Active (Complete)** |
| [`04_Project_Estimation_and_Planning/`](./04_Project_Estimation_and_Planning/) | COCOMO estimation, WBS, Gantt schedule, Critical Path Analysis, Resource Plan, Risk Register, and Phase 4 summary. | **Active (Complete)** |
| [`05_Testing_and_Quality_Assurance/`](./05_Testing_and_Quality_Assurance/) | Software Test Plan, 53 designed test cases & fictional test data, test traceability matrix, empty Defect Log, and QA summary (Not Executed). | **Active (Design Complete)** |
| [`06_Risk_Management/`](./06_Risk_Management/) | Risk Mitigation, Monitoring, and Management (RMMM) Plan, Monitoring & Control Plan, and Risk Management Summary (separate from Phase 4 Risk Register). | **Active (Complete)** |
| [`07_Deployment_and_DevOps/`](./07_Deployment_and_DevOps/) | DevOps & CI/CD Plan, Role-Based Deployment Procedures, Deployment & Closure Note, and Phase 7 summary (Planned). | **Active (Complete)** |
| [`docs_and_references/`](./docs_and_references/) | Original case study PDF and supporting reference materials. | **Active** |

---

## 6. Phase 1 Documentation Index (`01_Project_Overview/`)

| Document | Description |
| :--- | :--- |
| [Project_Charter.md](./01_Project_Overview/Project_Charter.md) | Project overview, problem definition, objectives, constraints, dependencies, and success criteria. |
| [Project_Scope.md](./01_Project_Overview/Project_Scope.md) | Explicit in-scope capabilities and out-of-scope exclusions. |
| [Project_Assumptions.md](./01_Project_Overview/Project_Assumptions.md) | Proposed academic assumptions (4 hostels, 120 rooms, 260 beds) and operational rules. |
| [Stakeholders_and_Responsibilities.md](./01_Project_Overview/Stakeholders_and_Responsibilities.md) | Identification of all 8 internal and external project stakeholders. |
| [User_Access_and_Responsibilities.md](./01_Project_Overview/User_Access_and_Responsibilities.md) | Role-responsibility matrix and separation of duties across the 4 user roles. |
| [System_Overview_and_Integrations.md](./01_Project_Overview/System_Overview_and_Integrations.md) | System boundaries and external integrations with the SIS and Fee Management System. |
| [Hostel_Management_Workflow.md](./01_Project_Overview/Hostel_Management_Workflow.md) | High-level operational flowchart and descriptions of the 10 core processes. |
| [Project_Foundation_Review.md](./01_Project_Overview/Project_Foundation_Review.md) | Phase 1 verification checklist against Case Study No. 167 and phase summary. |
| [SDLC_Process_Model_Comparison.md](./01_Project_Overview/SDLC_Process_Model_Comparison.md) | Comparison of Waterfall, Agile, and Incremental SDLC models with justification for SmartHostel. |

---

## 7. Phase 2 Documentation Index (`02_Requirements/`)

| Document | Description |
| :--- | :--- |
| [Software_Requirements_Specification.md](./02_Requirements/Software_Requirements_Specification.md) | Complete SRS covering 12 Functional Requirements (`FR-01`–`FR-12`), 8 measurable Non-Functional Requirements (`NFR-01`–`NFR-08`), external interfaces, business rules, and MoSCoW prioritization. |
| [Requirements_Traceability_Matrix.md](./02_Requirements/Requirements_Traceability_Matrix.md) | Full traceability mapping all 20 requirements to project objectives, modules, verification methods, and acceptance criteria. |
| [Requirements_Review.md](./02_Requirements/Requirements_Review.md) | Phase 2 verification checklist confirming requirement counts, measurability, traceability, and Phase 1 consistency. |

---

## 8. Phase 3 Documentation Index (`03_System_Design/`)

| Document | Description |
| :--- | :--- |
| [Use_Case_Diagram.md](./03_System_Design/UML_Diagrams/Use_Case_Diagram.md) | System boundary, four internal actors, external SIS/FMS systems, and core use cases with `<<include>>`/`<<extend>>` relationships. |
| [Class_Diagram.md](./03_System_Design/UML_Diagrams/Class_Diagram.md) | Core domain classes, `User` inheritance hierarchy, associations, multiplicities, constraints, and external integration interfaces. |
| [Room_Allocation_Activity_Diagram.md](./03_System_Design/UML_Diagrams/Room_Allocation_Activity_Diagram.md) | Swimlane-based room allocation workflow with SIS check, duplicate/capacity checks, fee validation, and mandatory Warden approval. |
| [Room_Allocation_Sequence_Diagram.md](./03_System_Design/UML_Diagrams/Room_Allocation_Sequence_Diagram.md) | Chronological message sequence and 7 alternative flows (`alt`) for room allocation across actors, services, and external systems. |
| [System_Design_Review.md](./03_System_Design/System_Design_Review.md) | Phase 3 design decisions, SRS-to-UML traceability, consistency verification, and notation limitations. |

---

## 9. Phase 4 Documentation Index (`04_Project_Estimation_and_Planning/`)

| Document | Description |
| :--- | :--- |
| [COCOMO_Estimation_Report.md](./04_Project_Estimation_and_Planning/COCOMO_Estimation_Report.md) | Semi-Detached Basic COCOMO estimation (8.0 KLOC, 30.80 person-months, 8.30 months, 3.71 FTE). |
| [Work_Breakdown_Structure.md](./04_Project_Estimation_and_Planning/Work_Breakdown_Structure.md) | 8-phase, 14-work-package WBS table and Mermaid hierarchy tree. |
| [Project_Schedule_and_Gantt_Chart.md](./04_Project_Estimation_and_Planning/Project_Schedule_and_Gantt_Chart.md) | 160-working-day (32-week, ~7.38-month) project schedule, 8 milestones, and Mermaid Gantt chart. |
| [Critical_Path_Analysis.md](./04_Project_Estimation_and_Planning/Critical_Path_Analysis.md) | Forward/backward pass CPM calculations (160-day critical path), float analysis, and Mermaid network diagram. |
| [Resource_Plan.md](./04_Project_Estimation_and_Planning/Resource_Plan.md) | Time-phased resource allocation (666.0 person-days / 30.73 PM, 4.16 FTE avg), COCOMO reconciliation, and non-human resources. |
| [Risk_Register.md](./04_Project_Estimation_and_Planning/Risk_Register.md) | 12 scored project risks (`R-01`–`R-12`) with priority bands and risk matrix (RMMM pending in Phase 6). |
| [Project_Estimation_and_Planning_Summary.md](./04_Project_Estimation_and_Planning/Project_Estimation_and_Planning_Summary.md) | Phase 4 consistency checks, summary, and completion checklist. |

---

## 10. Phase 5 Documentation Index (`05_Testing_and_Quality_Assurance/`)

| Document | Description |
| :--- | :--- |
| [Software_Test_Plan.md](./05_Testing_and_Quality_Assurance/Software_Test_Plan.md) | Testing objectives, scope, levels, types, proposed environment, entry/exit criteria, and defect lifecycle. |
| [Test_Cases_and_Test_Data.md](./05_Testing_and_Quality_Assurance/Test_Cases_and_Test_Data.md) | 53 structured test cases (`TC-AUTH-*`, `TC-ROOM-*`, `TC-ALLOC-*`, `TC-FEE-*`, `TC-VIS-*`, `TC-COMP-*`, `TC-NFR-*`) marked `Not Executed`, plus fictional test data. |
| [Requirements_Test_Traceability_Matrix.md](./05_Testing_and_Quality_Assurance/Requirements_Test_Traceability_Matrix.md) | Maps all 12 FRs and 8 NFRs to test cases (100% test design coverage, 0% execution coverage). |
| [Defect_Log.md](./05_Testing_and_Quality_Assurance/Defect_Log.md) | Severity/priority definitions and empty Defect Log ready for future execution findings. |
| [Testing_and_QA_Summary.md](./05_Testing_and_Quality_Assurance/Testing_and_QA_Summary.md) | Phase 5 summary distinguishing designed artifacts from unexecuted tests. |

---

## 11. Phase 6 Documentation Index (`06_Risk_Management/`)

| Document | Description |
| :--- | :--- |
| [Risk_Mitigation_Monitoring_and_Management_Plan.md](./06_Risk_Management/Risk_Mitigation_Monitoring_and_Management_Plan.md) | Detailed mitigation plans, contingency plans, residual risk assessment, ownership, and escalation procedures for all 12 risks (`R-01`–`R-12`). |
| [Risk_Monitoring_and_Control_Plan.md](./06_Risk_Management/Risk_Monitoring_and_Control_Plan.md) | Repeatable monitoring process, proposed schedule, observable triggers/indicators, status lifecycle, and reusable review template. |
| [Risk_Management_Summary.md](./06_Risk_Management/Risk_Management_Summary.md) | Phase 6 summary confirming full coverage of the Phase 4 Risk Register and noting planned-only status. |

---

## 12. Phase 7 Documentation Index (`07_Deployment_and_DevOps/`)

| Document | Description |
| :--- | :--- |
| [DevOps_and_CI_CD_Plan.md](./07_Deployment_and_DevOps/DevOps_and_CI_CD_Plan.md) | Proposed 12-stage Continuous Delivery pipeline, lightweight toolchain, 4-environment strategy, quality/security gates, and Mermaid diagram. |
| [Role_Based_Deployment_Procedures.md](./07_Deployment_and_DevOps/Role_Based_Deployment_Procedures.md) | Separation of deployment-team vs. 4 application user roles, 12-step release procedure, security controls, and rollback workflow. |
| [Deployment_and_Closure_Note.md](./07_Deployment_and_DevOps/Deployment_and_Closure_Note.md) | Formal academic deployment approach (planned), readiness checklist, closure activities, lessons learned, and full deliverables table. |
| [Deployment_and_DevOps_Summary.md](./07_Deployment_and_DevOps/Deployment_and_DevOps_Summary.md) | Phase 7 verification summary and honest implementation status. |
