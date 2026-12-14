# System Boundaries and Integrations: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  

---

## 1. Purpose

This document defines the operational boundary between **SmartHostel** and external university systems. As mandated by Case Study No. 167, SmartHostel must integrate with two external systems:
1. **University Student Information System (SIS)**
2. **University Fee Management System**

*(Note: In Phase 1, these integrations are defined conceptually at the boundary level. No actual APIs, code, or simulated integrations are built in Phase 1.)*

---

## 2. System Boundary Diagram

```mermaid
flowchart LR
    subgraph External_SIS ["External: University Student Information System (SIS)"]
        SIS[(Student Master Data & Enrollment)]
    end

    subgraph SmartHostel_Boundary ["Internal Boundary: SmartHostel System"]
        SH_Auth["User Authentication & RBAC"]
        SH_Stud["Student Hostel Profile"]
        SH_Room["Hostel, Room & Allocation Engine"]
        SH_Fee["Hostel Fee Status Tracker"]
        SH_Vis["Visitor Registration & Logs"]
        SH_Comp["Complaint & Maintenance Tracking"]
        SH_Rep["Occupancy & Management Reports"]
    end

    subgraph External_Fee ["External: University Fee Management System"]
        FMS[(Fee Invoicing, Payments & Ledger)]
    end

    SIS -->|"Student ID, Name, Enrollment Status, Contact Info"| SH_Stud
    FMS -->|"Fee Status (Paid/Pending/Overdue), Payment Ref"| SH_Fee
    SH_Room -.->|"Allocation / Residency Status (if required for billing)"| FMS
```

---

## 3. Internal vs. External Responsibilities

### 3.1 Managed Internally by SmartHostel
* **User Authentication & Role-Based Access Control (RBAC):** Managing login access and permissions for Students, Wardens, Administrators, and Maintenance Staff.
* **Hostel & Room Inventory:** Maintaining definitions for the 4 hostels, 120 rooms, room types (Single/Double/Triple), and 260-bed capacity.
* **Accommodation Requests & Room Allocation:** Processing student requests, enforcing single-active-allocation and capacity rules, recording warden approvals/rejections, and updating occupancy.
* **Visitor Registration:** Recording visitor details, entry/exit timestamps, and links to resident students.
* **Complaint Management:** Logging student complaints, supporting warden review/assignment, and tracking maintenance progress and resolution.
* **Hostel Fee Status Tracking:** Storing and displaying synchronized hostel fee statuses for allocation checks and administrative monitoring.
* **Reporting:** Generating occupancy, allocation, visitor, complaint, and fee status summary reports.

### 3.2 Managed Externally (Outside SmartHostel)
* **Academic & Master Student Records (SIS):** Admissions, course registration, academic grades, academic attendance, and official student enrollment status.
* **Financial Accounting & Payment Processing (Fee Management System):** Fee structure calculation, invoice generation, online/offline payment collection, receipts, refunds, and university financial ledgers.

---

## 4. Required External Integrations

### 4.1 Integration 1: University Student Information System (SIS)

| Aspect | Specification |
| :--- | :--- |
| **Information Received by SmartHostel** | Student unique identifier (Student ID), full name, contact information, program/year, and active enrollment/eligibility status. |
| **Information Sent by SmartHostel** | None required for core operation (or optional read-back/reference of hostel residency flag if requested by university policy). |
| **Why Integration Is Required** | Eliminates duplicate manual entry of student details, prevents fragmented student records, and ensures only currently enrolled, eligible students can apply for or hold hostel rooms. |
| **Responsibilities Remaining with SIS** | Authoritative ownership of student identity, academic enrollment status, and demographic master data. SmartHostel does not modify academic or SIS master records. |

### 4.2 Integration 2: University Fee Management System

| Aspect | Specification |
| :--- | :--- |
| **Information Received by SmartHostel** | Student hostel fee status (e.g., *Paid*, *Pending*, *Overdue*), payment reference/receipt identifier, and payment verification timestamp. |
| **Information Sent by SmartHostel** | Approved room allocation / room-type assignment status (if the Fee Management System requires residency confirmation to generate or reconcile hostel fee invoices). |
| **Why Integration Is Required** | Resolves the manual difficulty of tracking hostel fee payments alongside room allocations, enabling wardens and administrators to verify fee compliance before or during residency. |
| **Responsibilities Remaining with Fee System** | Fee calculation, billing/invoicing, payment gateway/cashier processing, financial reconciliation, and accounting ledgers. SmartHostel never processes payments directly. |

---

## 5. Boundary Assumptions & Constraints
* SmartHostel treats the SIS as the single source of truth for student identity and enrollment.
* SmartHostel treats the Fee Management System as the single source of truth for financial payments.
* Detailed interface protocols (e.g., REST APIs, batch sync, or data schemas) will be specified in Phase 2/Phase 3 after coordination with SIS and Fee Management System representatives.
