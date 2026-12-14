# High-Level System Workflow: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  

---

## 1. Purpose

This document describes the high-level operational workflow of **SmartHostel**, showing how the ten core processes interact across the four user roles and external systems.

*(Note: Detailed UML Use Case, Class, Activity, and Sequence diagrams belong to the System Design phase and are intentionally not created in Phase 1.)*

---

## 2. High-Level Process Flowchart

```mermaid
flowchart TD
    Start([User Accesses SmartHostel]) --> Auth["1. User Authentication & Role Verification"]
    Auth --> RoleCheck{"User Role?"}

    RoleCheck -->|Student| StudInfo["2. Student Information Access (via SIS Sync)"]
    StudInfo --> ActionChoice{"Student Action"}

    ActionChoice -->|Apply for Room| Req["3. Submit Accommodation Request"]
    Req --> Avail["4. Room Availability & Duplicate Allocation Check"]
    Avail --> FeeChk["7. Fee Status Verification (via Fee System)"]
    FeeChk --> WardenRev["5. Warden Review & Approval/Rejection"]
    WardenRev -->|Approved| Alloc["6. Room Allocation & Occupancy Update"]
    WardenRev -->|Rejected| EndFlow([End / Notify Student])

    ActionChoice -->|Check Fee| FeeView["7. View Hostel Fee Status"]
    ActionChoice -->|Register Visitor| Vis["8. Visitor Registration & Entry/Exit Log"]
    ActionChoice -->|Report Issue| Comp["9. Complaint Registration"]

    RoleCheck -->|Warden| WardenDash["Monitor Occupancy, Visitors & Requests"]
    WardenDash --> WardenRev
    WardenDash --> CompAssign["10a. Review & Assign Complaint to Maintenance"]

    RoleCheck -->|Maintenance Staff| MaintView["10b. View Assigned Complaints"]
    Comp --> CompAssign
    CompAssign --> MaintView
    MaintView --> MaintRes["10c. Update Progress & Record Resolution"]

    RoleCheck -->|Administrator| AdminOps["Manage Hostels, Rooms, Users & Reports"]
```

---

## 3. Core Workflow Processes

### 3.1 User Authentication
* All users (Students, Wardens, Administrators, Maintenance Staff) authenticate via SmartHostel login credentials.
* Upon authentication, the system enforces role-based access control so each user sees only authorized modules and data.

### 3.2 Student Information Access
* When a student logs in or is referenced by an administrator/warden, SmartHostel accesses verified student details (Student ID, name, enrollment status) synchronized from the University Student Information System (SIS).

### 3.3 Accommodation Request
* An eligible, active student submits an accommodation request indicating preferred hostel and room type (Single, Double, or Triple).
* The system verifies that the student does not already hold an active room allocation.

### 3.4 Room Availability Checking
* SmartHostel checks real-time room inventory across the 4 hostels (120 rooms, 260 beds) to identify rooms of the requested type with available bed capacity.

### 3.5 Warden Approval
* Pending accommodation requests are routed to the Hostel Warden.
* The Warden reviews the request alongside room availability and student fee/eligibility status, then **approves** or **rejects** the request.

### 3.6 Room Allocation and Occupancy Update
* Upon Warden approval, SmartHostel creates an active room allocation linking the student to the specific room/bed.
* Room occupancy and available bed counts are updated immediately, preventing duplicate assignments or over-capacity bookings.

### 3.7 Fee Tracking
* SmartHostel retrieves/synchronizes hostel fee status (*Paid*, *Pending*, *Overdue*) from the external University Fee Management System.
* Students can view their own fee status, Wardens can verify fee compliance during allocation, and Administrators can monitor fee records across all hostels.

### 3.8 Visitor Registration
* Visitor details (visitor name, contact/ID reference, visited resident student, entry timestamp, and exit timestamp) are recorded in SmartHostel.
* Wardens monitor hostel visitor logs, and Administrators can include visitor summaries in management reports.

### 3.9 Complaint Registration
* Resident students submit maintenance or room complaints (specifying category, description, and room context).
* The complaint is recorded with an initial status (e.g., *Submitted*) visible to the student and the Hostel Warden.

### 3.10 Maintenance Assignment and Resolution
* The Warden reviews submitted complaints and assigns each complaint to an appropriate Maintenance Staff member.
* Assigned Maintenance Staff view their task queue, update complaint progress (e.g., *In Progress*), and record resolution details when the issue is fixed (*Resolved*), updating visibility for both the student and the Warden.
