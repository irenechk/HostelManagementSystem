# Project Charter: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Course:** Software Engineering & Project Management  
**Phase:** Phase 1 – Project Foundation  

---

## 1. Document Purpose and Navigation

This Project Charter establishes the foundation for **SmartHostel – University Hostel and Accommodation Management System** (Case Study No. 167). It defines the project overview, problem statement, objectives, high-level constraints, dependencies, and initial success criteria.

To avoid duplication, detailed specifications for Phase 1 are maintained in the companion documents below:

| Document | Focus Area | Link |
| :--- | :--- | :--- |
| **Project Scope** | In-scope capabilities and explicit exclusions | [Project_Scope.md](./Project_Scope.md) |
| **Project Assumptions** | Proposed academic assumptions for capacity, rooms, and operations | [Project_Assumptions.md](./Project_Assumptions.md) |
| **Stakeholders & Responsibilities** | Internal and external stakeholders, expectations, and involvement | [Stakeholders_and_Responsibilities.md](./Stakeholders_and_Responsibilities.md) |
| **User Access & Responsibilities** | Role-responsibility matrix for the four system user groups | [User_Access_and_Responsibilities.md](./User_Access_and_Responsibilities.md) |
| **System Overview & Integrations** | Internal boundaries and SIS / Fee Management System integrations | [System_Overview_and_Integrations.md](./System_Overview_and_Integrations.md) |
| **Hostel Management Workflow** | End-to-end operational process flow across core modules | [Hostel_Management_Workflow.md](./Hostel_Management_Workflow.md) |
| **Project Foundation Review** | Verification against Case Study No. 167 and Phase 1 sign-off | [Project_Foundation_Review.md](./Project_Foundation_Review.md) |

---

## 2. Project Overview

* **Project Title:** SmartHostel – University Hostel and Accommodation Management System
* **Case Study Number:** 167
* **Project Description:** SmartHostel is a centralized, role-based software system designed to manage university hostel operations, including student accommodation requests, room allocation, occupancy tracking, visitor registration, complaint management, and hostel fee status tracking.
* **Background:** The university operates multiple residential hostels and currently relies on separate, manual record-keeping processes for room assignments, student details, visitor logs, maintenance complaints, and fee payments. As student enrollment and hostel operations grow, maintaining disconnected records across hostels creates operational bottlenecks and data inconsistencies.
* **Existing Problems:** The manual, fragmented approach leads to duplicate room assignments, delayed complaint resolution, difficulties in tracking real-time hostel occupancy, scattered student and hostel records, inefficient visitor logging, and challenges in verifying hostel fee payments.
* **Proposed Solution:** Develop an integrated hostel management system that centralizes hostel-related workflows under a unified data store with role-based access control, automated room-availability and duplicate-allocation checks, structured complaint lifecycles, organized visitor logs, and integration with existing university Student Information and Fee Management systems.
* **Intended Users:**
  1. **Students** (prospective and resident hostel students)
  2. **Wardens** (hostel-level supervisory staff)
  3. **Administrators** (central hostel and university administrative staff)
  4. **Maintenance Staff** (personnel responsible for resolving facility and room complaints)
* **Expected Benefits:**
  * Elimination of duplicate active room allocations.
  * Accurate, up-to-date visibility into hostel and room occupancy.
  * Centralized and consistent student accommodation records.
  * Faster, traceable complaint assignment and resolution.
  * Organized and auditable visitor entry/exit records.
  * Clear visibility into hostel fee payment status linked to student records.

---

## 3. Problem Definition

Currently, the university manages its hostels through separate manual registers and disconnected records. This fragmented setup creates six core operational problems:

1. **Duplicate Room Allocation:** Without a centralized, real-time check of active room assignments, the same bed or room can be inadvertently assigned to multiple students, or a single student may be recorded across more than one active allocation.
2. **Fragmented Student Records:** Student personal details, academic eligibility, and hostel allocation histories are stored separately across different hostel offices, making it difficult to maintain a single, accurate view of each resident.
3. **Difficulty Tracking Room Occupancy:** Determining vacant beds, occupied rooms, and overall capacity across multiple hostels requires manual tallying of paper registers or spreadsheets, which is error-prone and slow.
4. **Delays in Complaint Resolution:** Student maintenance complaints are logged manually without standardized status tracking or clear assignment to maintenance personnel, resulting in lost requests, lack of accountability, and delayed repairs.
5. **Inefficient Visitor Record Management:** Paper-based visitor logs at hostel entrances are difficult to search, audit, or link reliably to resident students, weakening campus security and record accuracy.
6. **Difficulty Tracking Hostel Fee Payments:** Because fee records are maintained separately from room allocation records, hostel staff cannot easily verify whether a student has paid or has pending hostel fees before approving or renewing accommodation.

### How SmartHostel Addresses These Problems

At a high level, SmartHostel resolves these issues by:
* Centralizing hostel, room, allocation, visitor, and complaint records in a single integrated system.
* Enforcing allocation rules that prevent a student from holding more than one active room assignment and prevent over-allocating room capacity.
* Updating room occupancy automatically whenever an allocation is approved or vacated.
* Providing a structured complaint workflow from submission to warden review, maintenance assignment, and resolution.
* Digitizing visitor registration with entry/exit tracking linked to resident students.
* Integrating with the university's Student Information System (SIS) and Fee Management System to validate student eligibility and synchronize fee payment status.

---

## 4. Project Objectives

SmartHostel is guided by the following measurable, non-numerical Phase 1 objectives (detailed quantitative metrics and Non-Functional Requirements will be established in Phase 2):

1. **Centralized Hostel Management:** Consolidate student accommodation, room inventory, visitor logs, complaints, and fee status tracking into one integrated platform.
2. **Accurate Room Allocation:** Ensure room assignments respect room capacity limits and student eligibility verified against university records.
3. **Prevention of Duplicate Active Allocations:** Enforce system-level validation so no student can hold more than one active room allocation simultaneously and no bed can be double-booked.
4. **Improved Occupancy Tracking:** Maintain real-time visibility of occupied and available beds across all hostels and room types, supporting management reporting.
5. **Efficient Complaint Tracking:** Provide end-to-end visibility of maintenance complaints from student submission through warden review, maintenance staff assignment, and resolution.
6. **Organized Visitor Registration:** Record and track hostel visitor entries and exits with clear association to resident students and warden oversight.
7. **Hostel Fee Tracking:** Track hostel fee statuses (e.g., Paid, Pending, Overdue) in alignment with the university Fee Management System.
8. **Role-Based Access Control:** Enforce strict, non-overlapping permissions for the four specified user groups: Students, Wardens, Administrators, and Maintenance Staff.

---

## 5. Project Constraints and Dependencies

### 5.1 Project Constraints

| Constraint Category | Description |
| :--- | :--- |
| **Data Security** | Student personal data, fee statuses, and visitor logs must be protected against unauthorized access or tampering. |
| **Role-Based Access** | Every user action must be restricted strictly to the permissions assigned to their role (Student, Warden, Administrator, Maintenance Staff). |
| **Accuracy of Student Records** | SmartHostel relies on accurate, up-to-date student enrollment and demographic data from the university's Student Information System. |
| **Database Consistency** | Room occupancy counts, active allocations, and complaint states must remain consistent under concurrent operations (e.g., simultaneous allocation approvals). |
| **External System Availability** | Verification of student eligibility and fee status depends on the availability and responsiveness of external university systems. |
| **Budget and Time Limitations** | As an academic/university project, development must remain within the defined semester timeline and allocated project resources without scope creep. |
| **User Adoption and Training** | Transitioning from manual registers to a digital system requires clear workflows and basic training for wardens, administrators, maintenance staff, and students. |

### 5.2 External Dependencies

SmartHostel depends on two external university services mandated by Case Study No. 167:
1. **University Student Information System (SIS):** Required to verify active student enrollment, student identifiers, and basic student details.
2. **University Fee Management System:** Required to verify hostel fee payment records and synchronize payment statuses.

*(See [System_Overview_and_Integrations.md](./System_Overview_and_Integrations.md) for detailed boundary and data-exchange definitions.)*

---

## 6. Initial Project Success Criteria

Phase 1 establishes the following high-level criteria by which the completed SmartHostel system will be evaluated (detailed acceptance tests and measurable NFR thresholds will be defined in later phases):

* **Zero Duplicate Active Allocations:** The system prevents any student from holding multiple active room allocations and prevents assigning more students than a room's defined capacity.
* **Accurate Room Occupancy Information:** Hostel and room occupancy summaries accurately reflect current approved allocations at all times.
* **Accurate Student Records:** Resident student profiles align with verified data from the Student Information System.
* **Valid Fee Records:** Hostel fee statuses displayed in SmartHostel accurately reflect payment records from the Fee Management System.
* **Proper Visitor Record Tracking:** All visitor entries and exits are logged with timestamps and linked to valid resident students.
* **Complaint Status Visibility:** Students, wardens, and maintenance staff can view accurate, up-to-date statuses for all submitted complaints through resolution.
* **Correct Role-Based Permissions:** Users can only access data and perform actions authorized for their assigned role.
* **Successful External Communication:** SmartHostel exchanges required student and fee information reliably with the SIS and Fee Management System.
