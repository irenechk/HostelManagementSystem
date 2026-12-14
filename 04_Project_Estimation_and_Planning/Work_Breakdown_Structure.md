# Work Breakdown Structure (WBS): SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  

---

## 1. Purpose

This document defines the hierarchical **Work Breakdown Structure (WBS)** for **SmartHostel**, decomposing the project (`1.0`) into 8 lifecycle phases (`1.1`–`1.8`) and 14 actionable work packages (`1.1.1`–`1.8.1`) aligned with Case Study No. 167 and the approved scope.

---

## 2. WBS Hierarchy Diagram

```mermaid
flowchart TD
    Root["1.0 SmartHostel Project"]

    P1["1.1 Initiation & Planning"]
    P2["1.2 Requirements Engineering"]
    P3["1.3 System Design & UML"]
    P4["1.4 Estimation & Planning"]
    P5["1.5 Development & Implementation"]
    P6["1.6 Testing & QA"]
    P7["1.7 Deployment & DevOps"]
    P8["1.8 Project Closure"]

    Root --> P1
    Root --> P2
    Root --> P3
    Root --> P4
    Root --> P5
    Root --> P6
    Root --> P7
    Root --> P8

    P1 --> W1["1.1.1 Project Initiation & Foundation (8d)"]
    P2 --> W2["1.2.1 Requirements Engineering & SRS (15d)"]
    P3 --> W3["1.3.1 System Design & UML Diagrams (15d)"]
    P4 --> W4["1.4.1 COCOMO, WBS, Schedule, CPM & Risks (10d)"]

    P5 --> W51["1.5.1 Database Schema & Core Backend (15d)"]
    P5 --> W52["1.5.2 Auth, RBAC & SIS/FMS Integrations (20d)"]
    P5 --> W53["1.5.3 Allocation, Occupancy & Fee Modules (24d)"]
    P5 --> W54["1.5.4 Visitor & Complaint Modules (16d)"]
    P5 --> W55["1.5.5 Frontend UI Integration for 4 Roles (18d)"]

    P6 --> W61["1.6.1 System, Concurrency & Integration QA (15d)"]
    P6 --> W62["1.6.2 UAT & Defect Resolution (10d)"]

    P7 --> W71["1.7.1 CI/CD & Deployment Preparation (8d)"]
    P7 --> W72["1.7.2 Production Deployment & Rollout (5d)"]

    P8 --> W81["1.8.1 Project Closure & Handover (5d)"]
```

---

## 3. WBS Work Package Table

*(Note: Activity IDs `A`–`N` link each work package directly to [Project_Schedule_and_Gantt_Chart.md](./Project_Schedule_and_Gantt_Chart.md) and [Critical_Path_Analysis.md](./Critical_Path_Analysis.md).)*

| WBS ID | Activity ID | Work Package Name | Description | Deliverable | Responsible Role | Est. Duration |
| :--- | :---: | :--- | :--- | :--- | :--- | :---: |
| **1.1.1** | **A** | Project Initiation & Foundation | Define charter, scope, assumptions (4 hostels, 120 rooms, 260 beds), stakeholders, roles, and workflow. | `01_Project_Overview/` (8 docs) | Project Manager / Business Analyst | 8 days |
| **1.2.1** | **B** | Requirements Engineering & SRS | Elicit and document 12 FRs, 8 measurable NFRs, business rules, and traceability matrix. | `02_Requirements/` (SRS, RTM, Review) | Business Analyst | 15 days |
| **1.3.1** | **C** | System Design & UML Diagrams | Produce Use Case, Class, Room Allocation Activity, and Room Allocation Sequence diagrams. | `03_System_Design/` (4 UML docs, Review) | System Designer | 15 days |
| **1.4.1** | **D** | Project Estimation & Planning | Perform COCOMO estimation, WBS, Gantt schedule, CPM analysis, Resource Plan, and Risk Register. | `04_Project_Estimation_and_Planning/` (7 docs) | Project Manager | 10 days |
| **1.5.1** | **E** | Database Schema & Core Backend | Set up database tables/constraints (hostels, rooms, allocations, visitors, complaints) and core backend APIs. | Core Backend & DB Schema | Database Developer / Backend Developer | 15 days |
| **1.5.2** | **F** | Auth, RBAC & SIS/FMS Integrations | Implement login, salted password hashing, 4-role RBAC guards, and SIS/FMS integration connectors. | Auth, RBAC & Integration Modules | Backend Developer | 20 days |
| **1.5.3** | **G** | Allocation, Occupancy & Fee Modules | Implement accommodation requests, Warden approval/rejection, atomic duplicate/capacity checks, occupancy, and fee status validation. | Allocation & Fee Tracking Modules | Backend Developer | 24 days |
| **1.5.4** | **H** | Visitor & Complaint Modules | Implement visitor entry/exit logging and complaint submission, Warden assignment, and Maintenance Staff resolution. | Visitor & Complaint Modules | Backend Developer | 16 days |
| **1.5.5** | **I** | Frontend UI Integration (4 Roles) | Build role-specific web dashboards for Students, Wardens, Administrators, and Maintenance Staff. | Integrated Web Frontend | Frontend Developer | 18 days |
| **1.6.1** | **J** | System, Concurrency & Integration QA | Execute functional, RBAC, duplicate-allocation concurrency, fee validation, visitor, complaint, and SIS/FMS failure tests. | Test Report & Defect Log | QA/Test Engineer | 15 days |
| **1.6.2** | **K** | UAT & Defect Resolution | Conduct User Acceptance Testing with representative role users and resolve logged defects. | UAT Sign-off & Clean Build | QA/Test Engineer / Developers | 10 days |
| **1.7.1** | **L** | CI/CD & Deployment Preparation | Configure CI/CD pipeline, staging environment, daily backup scripts, and role-based deployment procedures. | CI/CD Pipeline & Staging Env | DevOps Engineer | 8 days |
| **1.7.2** | **M** | Production Deployment & Rollout | Deploy SmartHostel to production environment and verify health checks and role access. | Live Production Deployment | DevOps Engineer | 5 days |
| **1.8.1** | **N** | Project Closure & Handover | Finalize closure note, user guides/training materials, and academic handover documentation (with pending RMMM completed in Phase 6). | Closure Note & Final Package | Project Manager | 5 days |

---

## 4. Organization Logic

The WBS uses a unique hierarchical numbering scheme (`1.0` root → `1.1`–`1.8` lifecycle phases → `1.x.y` work packages) so each phase produces a verifiable deliverable before downstream work begins. Within **1.5 Development** and **1.6–1.7 QA & DevOps**, independent work packages (`1.5.3`/`1.5.4` and `1.6.1`/`1.7.1`) are separated so they can execute in parallel.
