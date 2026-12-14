# Project Scope: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  

---

## 1. Purpose

This document defines the functional boundaries of **SmartHostel** by separating the capabilities included in the project (**In Scope**) from university systems and features excluded from the project (**Out of Scope**). Keeping this boundary strict prevents scope creep and ensures alignment with Case Study No. 167.

*(Note: Detailed Functional Requirements [12 FRs] and Non-Functional Requirements [8 NFRs] are out of scope for Phase 1 and will be authored in Phase 2.)*

---

## 2. In Scope

SmartHostel will include only the following core capabilities required by Case Study No. 167:

1. **Student Information Management**
   * Maintaining hostel-specific student profiles linked to verified student data from the university Student Information System (SIS).
   * Viewing student accommodation history and current residency status.
2. **Hostel and Room Management**
   * Managing hostel records, room numbers, room types, and bed capacities.
   * Tracking room availability and occupancy status.
3. **Room Allocation**
   * Allowing eligible students to submit accommodation requests.
   * Enabling wardens to review, approve, or reject requests.
   * Preventing duplicate active room allocations and enforcing room capacity limits.
4. **Hostel Fee and Payment Tracking**
   * Tracking hostel fee payment statuses (e.g., Paid, Pending, Overdue) for resident and applicant students based on records from the University Fee Management System.
   * Providing fee status visibility to students, wardens (as needed for allocation), and administrators.
5. **Visitor Registration and Entry/Exit Tracking**
   * Registering visitors associated with resident students.
   * Recording visitor entry and exit timestamps and enabling warden monitoring.
6. **Complaint Registration and Tracking**
   * Allowing resident students to submit hostel/room maintenance complaints.
   * Providing real-time complaint status visibility to students and wardens.
7. **Complaint Assignment and Resolution by Maintenance Staff**
   * Assigning reviewed complaints to maintenance staff.
   * Enabling maintenance staff to view assigned complaints, update work progress, and record complaint resolution.
8. **Role-Based User Access**
   * Providing authenticated, role-specific access for the four designated user groups: **Students**, **Wardens**, **Administrators**, and **Maintenance Staff**.
9. **Hostel Occupancy and Management Reports**
   * Generating summary reports on hostel occupancy, room availability, fee status overview, visitor logs, and complaint resolution for administrative oversight.

---

## 3. Out of Scope

The following systems, modules, and technologies are **explicitly excluded** from SmartHostel as they are not part of Case Study No. 167:

| Excluded Area | Reason for Exclusion |
| :--- | :--- |
| **Payroll Management** | Handled by university HR/Finance; unrelated to hostel accommodation workflows. |
| **University Examination Management** | Handled by academic administration; outside hostel operations. |
| **Library Management** | Separate campus facility with its own dedicated system. |
| **Academic Attendance Management** | Academic tracking belongs to the university's academic/SIS modules, not hostel management. |
| **Transport Management** | Campus bus/shuttle operations are separate from residential hostel management. |
| **Food Ordering and Cafeteria Management** | Mess/cafeteria billing and food ordering are not specified in the case study. |
| **AI-Based Room Allocation** | Room allocation follows transparent rule-based availability and warden approval rather than AI/ML algorithms. |
| **Biometric Attendance** | Hardware biometric integration for student/staff attendance is not required by the case study. |
| **Mobile Applications** | Native iOS or Android mobile apps are excluded; SmartHostel is scoped as a centralized web-based system. |
| **Direct Online Payment Gateway Processing** | Financial payment collection and accounting remain with the external University Fee Management System. |

---

## 4. Scope Control Policy

Any request to add a feature listed in Section 3—or any capability not grounded in Case Study No. 167—requires formal change control and will not be introduced into SmartHostel without explicit academic/stakeholder approval.
