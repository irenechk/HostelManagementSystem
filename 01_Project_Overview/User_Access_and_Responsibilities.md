# User Roles and Responsibilities: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  

---

## 1. Purpose

This document defines the exact responsibilities and access boundaries for the **four system user roles** specified in Case Study No. 167:
1. **Students**
2. **Wardens**
3. **Administrators**
4. **Maintenance Staff**

Strict separation of duties ensures that operational approvals, master data configuration, personal requests, and maintenance execution do not overlap improperly.

---

## 2. Detailed Role Definitions

### 2.1 Students
Students are the primary residents and accommodation applicants. Their access is scoped strictly to their own profile, requests, allocation, fee status, visitor entries, and complaints.
* **Authorized Actions:**
  * View their personal hostel information and residency status.
  * Submit accommodation requests for available room types/hostels.
  * View their current and historical room allocation details.
  * Check their hostel fee payment status.
  * Register or submit visitor information for their own visitors as permitted by hostel rules.
  * Submit maintenance complaints and track their resolution status.
* **Restricted From:** Approving allocations, modifying hostel/room inventories, viewing other students' records or fee statuses, or updating maintenance resolution statuses.

### 2.2 Wardens
Wardens oversee day-to-day operations within their assigned hostel(s), acting as the approval authority for room allocations and the supervisor for residency, visitors, and complaints.
* **Authorized Actions:**
  * Review pending student accommodation requests.
  * Approve or reject room allocation requests (subject to room availability and eligibility/fee verification).
  * Monitor real-time hostel occupancy and bed availability.
  * Monitor visitor entry/exit records for their hostel.
  * Review submitted complaints and oversee assignment to maintenance staff.
* **Restricted From:** Modifying system-wide user roles/permissions, altering university master SIS/fee ledgers, or creating/deleting hostel infrastructure definitions (Administrator responsibility).

### 2.3 Administrators
Administrators manage system-wide master data, user access, financial record monitoring, and consolidated reporting across all 4 hostels.
* **Authorized Actions:**
  * Manage student hostel records (synchronized with SIS).
  * Manage hostel and room master records (hostel blocks, room numbers, room types, capacities).
  * Manage user accounts and role-based access permissions.
  * Monitor hostel fee records and payment statuses across hostels.
  * View and generate overall hostel occupancy, fee, visitor, and complaint management reports.
* **Restricted From:** Directly executing physical maintenance repairs or bypassing standard warden allocation workflows without auditability.

### 2.4 Maintenance Staff
Maintenance Staff are operational personnel responsible for executing repairs and resolving assigned complaints.
* **Authorized Actions:**
  * View maintenance complaints assigned to them (including hostel, room, and issue description).
  * Update complaint progress (e.g., *In Progress*).
  * Record complaint resolution details and mark assigned complaints as *Resolved*.
* **Restricted From:** Accessing student fee records, visitor logs, accommodation requests, room allocation approvals, or user/hostel administration.

---

## 3. Role-Responsibility Matrix

**Legend:**  
* **C** = Create / Submit  
* **R** = Read / View  
* **U** = Update / Modify  
* **A** = Approve / Reject / Assign  
* **—** = No Access  

| System Capability / Module | Student | Warden | Administrator | Maintenance Staff |
| :--- | :---: | :---: | :---: | :---: |
| **Own Hostel Profile & Info** | R | R (Hostel residents) | C / R / U | — |
| **Hostel & Room Master Records** | R (Availability only) | R | C / R / U | — |
| **User Accounts & Permissions** | — | — | C / R / U | — |
| **Accommodation Requests** | C / R (Own) | R / A | R | — |
| **Room Allocation & Occupancy** | R (Own) | R / A | R | — |
| **Hostel Fee Status Records** | R (Own) | R (For verification) | R (All) | — |
| **Visitor Registration & Logs** | C / R (Own visitors) | R (Hostel logs) | R (Reports) | — |
| **Complaint Submission** | C / R (Own) | R / A (Review & Assign) | R (Reports) | — |
| **Complaint Progress & Resolution** | R (Own status) | R (Monitor) | R (Reports) | R / U (Assigned only) |
| **Overall Occupancy & Mgmt Reports** | — | R (Hostel-level) | R (University-wide) | — |

---

## 4. Separation of Duties Summary

* **Allocation Governance:** Students *request*, Wardens *approve/reject*, and Administrators *configure* room inventory.
* **Complaint Lifecycle:** Students *submit*, Wardens *review/assign*, and Maintenance Staff *execute/resolve*.
* **Access & Master Data:** Only Administrators manage user permissions and hostel/room structures.
* **Data Privacy:** Maintenance Staff see only complaint-relevant location/issue details—never student fee or visitor records. Students see only their own records.
