# SmartHostel – University Hostel and Accommodation Management System


## 1. Project Overview

SmartHostel is a proposed university hostel management system designed to centralize and simplify hostel operations through a single integrated platform.

Universities often manage student records, room allocations, visitor entries, fee information and maintenance complaints using separate registers or spreadsheets. This manual approach can lead to duplicate room assignments, delayed complaint resolution, inaccurate occupancy records and difficulty accessing information.

SmartHostel addresses these problems by providing a structured system for managing hostel activities, maintaining organized records and controlling access based on user roles.

## 2. Project Objectives

- Centralize student, hostel and room information.
- Simplify accommodation requests and room allocation.
- Prevent duplicate allocations and room capacity violations.
- Track room availability and hostel occupancy.
- Maintain visitor entry and exit records.
- Improve complaint assignment and resolution tracking.
- Verify hostel fee status through the university's external fee system.
- Provide secure, role-based access to system information.

## 3. Main System Modules

| Module | Description |
|---|---|
| Student Management | Maintains student information and verifies student details through the University Student Information System (SIS). |
| Hostel and Room Management | Manages hostel records, room types, bed capacities and room availability. |
| Room Allocation | Handles accommodation requests, Warden approvals and duplicate allocation prevention. |
| Occupancy Tracking | Monitors occupied and available beds across hostels. |
| Fee Status Management | Retrieves and verifies hostel fee status through the external Fee Management System. |
| Visitor Management | Records visitor details and entry/exit information. |
| Complaint Management | Supports complaint submission, assignment, progress tracking and resolution. |
| Access Control and Reporting | Provides role-based permissions and hostel management reports. |

## 4. User Roles

SmartHostel defines four application user roles:

| User Role | Responsibilities |
|---|---|
| Student | View hostel information, submit accommodation requests, check allocation and fee status, register visitors and track complaints. |
| Warden | Approve or reject room requests, monitor hostel occupancy and visitors, and assign complaints. |
| Administrator | Manage student, hostel, room and user records, and access university-wide reports. |
| Maintenance Staff | View assigned complaints, update repair progress and record resolutions. |

## 5. Project Assumptions

The following values are proposed academic assumptions used for project planning and design. They are not confirmed university operational figures.

| Parameter | Assumption |
|---|---:|
| Number of hostels | 4 (H1–H4) |
| Rooms per hostel | 30 |
| Total rooms | 120 |
| Total bed capacity | 260 |
| Room types | Single, Double and Triple |
| Application user roles | 4 |

**Important system rules:**
- A student can have at most one active room allocation.
- A room cannot exceed its configured bed capacity.
- Every room allocation requires Warden approval.
- Student enrollment is verified through the external SIS.
- Fee status is retrieved through the external Fee Management System.
- SmartHostel does not process payments or modify the university's financial records.

## 6. External System Integrations

SmartHostel is designed to communicate with two existing university systems:

- **Student Information System (SIS):** Verifies student identity and active enrollment.
- **Fee Management System (FMS):** Retrieves hostel fee statuses such as Paid, Pending and Overdue.

These systems remain external to SmartHostel. The proposed integration allows information to be verified without replacing the university's existing systems.

## 7. Software Development Approach

The project follows the **Incremental SDLC Model**.

The model is selected because it supports detailed upfront requirements and system design while allowing the proposed system to be developed and tested in smaller increments.

The project documentation also includes comparisons of Waterfall, Agile and Incremental models.

## 8. Project Documentation Structure

The project is organized into seven phases, following the software engineering lifecycle.

```text
SmartHostel/
│
├── 01_Project_Overview/
│
├── 02_Requirements/
│
├── 03_System_Design/
│   └── UML_Diagrams/
│
├── 04_Project_Estimation_and_Planning/
│
├── 05_Testing_and_Quality_Assurance/
│
├── 06_Risk_Management/
│
├── 07_Deployment_and_DevOps/
│
├── docs_and_references/
│   └── smpm cs.pdf
│
└── README.md
```

### Phase Deliverables

| Phase | Contents |
|---|---|
| 01 – Project Overview | Project charter, scope, assumptions, stakeholders, responsibilities and system workflow. |
| 02 – Requirements | Software Requirements Specification (SRS), 12 Functional Requirements, 8 Non-Functional Requirements and traceability matrix. |
| 03 – System Design | Use Case, Class, Room Allocation Activity and Sequence diagrams. |
| 04 – Estimation and Planning | COCOMO estimation, Work Breakdown Structure, Gantt chart, Critical Path Analysis, resource plan and Risk Register. |
| 05 – Testing and Quality Assurance | Software Test Plan, 53 test cases, test traceability matrix and defect log. |
| 06 – Risk Management | Risk Mitigation, Monitoring and Management (RMMM) plan and risk monitoring procedures. |
| 07 – Deployment and DevOps | CI/CD plan, role-based deployment procedures and project closure documentation. |

The original Case Study No. 167 PDF is preserved in `docs_and_references/`.

## 9. Project Estimation Summary

The project uses the Semi-Detached Basic COCOMO model for its estimated software size of 8.0 KLOC.

| Estimation Parameter | Result |
|---|---:|
| Estimated Software Size | 8.0 KLOC |
| Estimated Effort | 30.80 Person-Months |
| Estimated Development Time | 8.30 Months |
| Average COCOMO Staffing | 3.71 FTE |
| Planned Schedule | 160 Working Days |
| Planned Resource Effort | 666 Person-Days |

These figures are planning estimates, not measurements from an implemented application.

