# SmartHostel – University Hostel and Accommodation Management System


## 1. Overview

SmartHostel is a proposed university hostel management system designed to centralize hostel operations, including student records, room allocation, occupancy tracking, visitor registration, fee status tracking and complaint management.

The system aims to reduce manual record-keeping, prevent duplicate room assignments, improve complaint tracking and simplify hostel occupancy management.

## 2. Major System Modules

1. **Student and Hostel Management:** Student records, hostel details and room configurations.
2. **Room Allocation:** Accommodation requests, Warden approvals and duplicate allocation prevention.
3. **Occupancy Tracking:** Room availability and bed occupancy monitoring.
4. **Fee Management:** Fee status verification through the external University Fee Management System.
5. **Visitor Management:** Visitor registration and entry/exit records.
6. **Complaint Management:** Complaint submission, assignment and resolution tracking.
7. **Access Control and Reporting:** Role-based permissions and hostel management reports.

## 3. User Roles

| Role | Responsibilities |
|---|---|
| Student | Submit accommodation requests, view allocation details, register visitors and track complaints. |
| Warden | Approve or reject allocations, monitor occupancy and assign complaints. |
| Administrator | Manage hostels, rooms, user records and management reports. |
| Maintenance Staff | View assigned complaints and update resolution progress. |

## 4. Project Assumptions

- 4 hostels (H1–H4).
- 30 rooms per hostel.
- 120 rooms in total.
- 260 beds in total.
- Three room types: Single, Double and Triple.
- One active room allocation per student.
- Warden approval is required for room allocation.
- SIS and Fee Management System are external integrations.

These are proposed academic assumptions, not confirmed university operational figures.

## 5. Project Folder Structure

```text
SmartHostel/
│
├── 01_Project_Overview/
├── 02_Requirements/
├── 03_System_Design/
├── 04_Project_Estimation_and_Planning/
├── 05_Testing_and_Quality_Assurance/
├── 06_Risk_Management/
├── 07_Deployment_and_DevOps/
│
├── docs_and_references/
│   └── smpm cs.pdf
│
└── README.md
```

## 6. Project Deliverables

| Phase | Deliverables |
|---|---|
| 1. Project Overview | Charter, scope, assumptions and stakeholder analysis |
| 2. Requirements | SRS with 12 FRs, 8 NFRs and traceability matrix |
| 3. System Design | Use Case, Class, Activity and Sequence diagrams |
| 4. Estimation and Planning | COCOMO, WBS, Gantt chart, critical path and resource plan |
| 5. Testing and QA | Test plan, 53 test cases, test traceability and defect log |
| 6. Risk Management | Risk Register, RMMM and monitoring plan |
| 7. Deployment and DevOps | CI/CD plan, deployment procedures and closure note |

