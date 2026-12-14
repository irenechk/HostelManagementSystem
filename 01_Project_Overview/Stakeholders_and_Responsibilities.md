# Stakeholder Analysis: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  

---

## 1. Purpose

This document identifies all internal and external stakeholders relevant to **SmartHostel**, detailing their roles, responsibilities, expectations, and level of involvement. Only stakeholders directly grounded in Case Study No. 167 and the university software project lifecycle are included.

---

## 2. Stakeholder Profiles

### 2.1 Students
* **Role:** Primary end users (prospective applicants and current hostel residents).
* **Responsibilities:**
  * Maintain accurate personal/contact details via SIS linkage.
  * Submit accommodation requests within eligible periods.
  * Check room allocation details and hostel fee payment status.
  * Submit visitor registration information as permitted by hostel rules.
  * Submit maintenance complaints and track resolution progress.
* **Expectations:**
  * Transparent, fair, and timely room allocation without duplicate assignments.
  * Easy visibility into room details, fee status, and complaint progress.
  * Prompt resolution of maintenance issues.
* **Level of Involvement:** **High** (daily/regular end users of the system).

### 2.2 Wardens
* **Role:** Hostel-level supervisory and operational decision-makers.
* **Responsibilities:**
  * Review student accommodation requests and approve or reject allocations.
  * Monitor real-time hostel occupancy and room availability.
  * Monitor visitor entry/exit logs for their assigned hostel.
  * Review incoming student complaints and oversee timely assignment/resolution.
* **Expectations:**
  * Accurate, real-time occupancy dashboards without manual counting.
  * Prevention of accidental double-booking of beds or students.
  * Clear visibility of visitor logs and open complaints.
* **Level of Involvement:** **High** (core operational users and approval authorities).

### 2.3 University Administrators
* **Role:** Central system and hostel administration staff.
* **Responsibilities:**
  * Manage master student hostel records, hostel definitions, and room inventories.
  * Manage user accounts and role-based access permissions.
  * Monitor overall hostel fee payment records and statuses.
  * Generate and review university-wide hostel occupancy and management reports.
* **Expectations:**
  * Centralized control over hostel configurations and user permissions.
  * Reliable integration with SIS and Fee Management System.
  * Accurate consolidated reports for university leadership.
* **Level of Involvement:** **High** (system administrators and central oversight).

### 2.4 Maintenance Staff
* **Role:** Facility and technical support personnel assigned to resolve hostel complaints.
* **Responsibilities:**
  * View maintenance complaints assigned to them.
  * Update complaint status as work progresses.
  * Record completion and resolution details once repairs are finished.
* **Expectations:**
  * Clear, unambiguous list of assigned tasks with room/hostel location details.
  * Simple workflow to update repair status without administrative overhead.
* **Level of Involvement:** **Medium** (task-driven operational users).

### 2.5 University Management
* **Role:** Project sponsor and executive decision-makers.
* **Responsibilities:**
  * Approve project scope, budget, and schedule.
  * Review high-level occupancy, fee compliance, and operational efficiency reports.
  * Enforce university hostel policies and governance.
* **Expectations:**
  * Elimination of duplicate room assignments and fragmented records.
  * Improved student satisfaction and operational transparency across all hostels.
  * On-time delivery within academic/institutional constraints.
* **Level of Involvement:** **Low–Medium** (periodic oversight, sponsorship, and milestone approval).

### 2.6 Student Information System (SIS) Representatives
* **Role:** Custodians/technical owners of the external University Student Information System.
* **Responsibilities:**
  * Provide interface specifications, data schemas, and access authorization for student enrollment and profile data.
  * Coordinate data synchronization rules and availability windows.
* **Expectations:**
  * SmartHostel consumes SIS data read-only (or via approved interfaces) without corrupting or duplicating authoritative student master records.
  * Compliance with university data privacy and security policies.
* **Level of Involvement:** **Medium** (integration planning, interface verification, and testing).

### 2.7 Fee Management System Representatives
* **Role:** Custodians/technical owners of the external University Fee Management System.
* **Responsibilities:**
  * Provide interface specifications for querying or receiving hostel fee payment statuses.
  * Clarify fee status definitions (e.g., Paid, Pending, Overdue) and reconciliation rules.
* **Expectations:**
  * SmartHostel accurately reflects payment statuses without altering financial ledger data.
  * Secure, authenticated data exchange between systems.
* **Level of Involvement:** **Medium** (integration planning, fee status validation, and testing).

### 2.8 Development and Testing Team
* **Role:** Software engineers, analysts, project managers, and QA testers building and verifying SmartHostel.
* **Responsibilities:**
  * Elicit and document requirements, design architecture/UML models, estimate effort, and plan schedules.
  * Implement SmartHostel according to Case Study No. 167 and verify all workflows (duplicate allocation prevention, fee validation, visitor tracking, complaint lifecycle).
* **Expectations:**
  * Clear, unambiguous, and stable requirements and assumptions.
  * Timely feedback and interface documentation from university and external system representatives.
* **Level of Involvement:** **High** (responsible for all project lifecycle deliverables).

---

## 3. Stakeholder Summary Matrix

| Stakeholder | Category | Primary Interest | Involvement Level |
| :--- | :--- | :--- | :---: |
| **Students** | System End User | Fair room allocation, fee/complaint visibility | High |
| **Wardens** | System End User | Occupancy accuracy, approvals, visitor/complaint oversight | High |
| **University Administrators** | System End User | Master data, permissions, fee monitoring, reports | High |
| **Maintenance Staff** | System End User | Clear assigned tasks and resolution updates | Medium |
| **University Management** | Project Sponsor | Operational efficiency, governance, reporting | Low–Medium |
| **SIS Representatives** | External System Owner | Secure, accurate student data exchange | Medium |
| **Fee Management Representatives** | External System Owner | Accurate fee status synchronization | Medium |
| **Development & Testing Team** | Project Execution | Clear scope, quality delivery, schedule adherence | High |
