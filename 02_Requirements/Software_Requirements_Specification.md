# Software Requirements Specification (SRS): SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Course:** Software Engineering & Project Management  
**Phase:** Phase 2 – Requirements Engineering  

---

## 1. Introduction

### 1.1 Purpose of the SRS
This Software Requirements Specification (SRS) defines the complete functional and non-functional requirements for **SmartHostel – University Hostel and Accommodation Management System** (Case Study No. 167). It serves as the authoritative baseline for system design, effort estimation, project planning, and quality assurance in subsequent phases.

### 1.2 Project Scope
SmartHostel centralizes hostel operations across the university's residential hostels, covering student hostel profile management, hostel and room inventory, room allocation with duplicate-prevention, real-time occupancy tracking, hostel fee status tracking, visitor registration, maintenance complaint management, role-based access control, and management reporting.

Systems outside SmartHostel—such as payroll, examinations, library, academic attendance, transport, cafeteria/food ordering, AI-based allocation, biometric attendance, mobile applications, and direct financial payment collection—remain explicitly out of scope as defined in [Project_Scope.md](../01_Project_Overview/Project_Scope.md).

### 1.3 Intended Audience
* **University Management & Course Evaluators:** To review requirement completeness and alignment with Case Study No. 167.
* **System Users (Students, Wardens, Administrators, Maintenance Staff):** To confirm operational workflows and role boundaries.
* **External System Representatives (SIS & Fee Management System):** To verify data exchange boundaries.
* **Development & Testing Team:** To guide system design, implementation, and verification.

### 1.4 Definitions and Abbreviations

| Term / Abbreviation | Definition |
| :--- | :--- |
| **SRS** | Software Requirements Specification |
| **FR** | Functional Requirement |
| **NFR** | Non-Functional Requirement |
| **RBAC** | Role-Based Access Control |
| **SIS** | University Student Information System |
| **FMS** | University Fee Management System |
| **RPO** | Recovery Point Objective |
| **RTO** | Recovery Time Objective |
| **MoSCoW** | Must Have, Should Have, Could Have, Won't Have |

---

## 2. Overall Description

### 2.1 Product Perspective
SmartHostel is a centralized, web-based internal university application designed to replace disconnected manual registers across multiple hostels. It operates as an independent hostel management platform that integrates with two existing external university systems:
1. **University Student Information System (SIS):** Source of truth for student identity and active enrollment.
2. **University Fee Management System (FMS):** Source of truth for hostel fee invoicing and payment status.

### 2.2 Product Functions
At a high level, SmartHostel provides:
* Role-based authentication and access control for four user groups.
* Student hostel record management linked to SIS data.
* Hostel and room configuration and real-time occupancy tracking.
* Accommodation request submission, warden approval/rejection, and duplicate-allocation prevention.
* Hostel fee status visibility synchronized with the Fee Management System.
* Digital visitor entry/exit registration and monitoring.
* End-to-end complaint registration, warden review, maintenance assignment, and resolution tracking.

### 2.3 User Classes and Characteristics

| User Class | Characteristics & Primary Interaction |
| :--- | :--- |
| **Students** | Enrolled university students (up to 260 residents plus applicants). Basic web literacy; access own profile, accommodation requests, room allocation, fee status, visitor registration, and complaints. |
| **Wardens** | Hostel supervisors (1 per hostel). Moderate administrative literacy; review/approve/reject allocations, monitor hostel occupancy and visitor logs, and review/assign complaints. |
| **Administrators** | Central hostel/university staff. High administrative literacy; manage student/hostel/room master records, user accounts/permissions, fee monitoring, and overall reports. |
| **Maintenance Staff** | Facility technicians. Task-focused web access; view assigned complaints, update repair progress, and record resolution details. |

### 2.4 Operating Environment
* **Client:** Standard modern desktop/laptop web browsers over the university campus network.
* **Server:** Centralized web application server and relational database management system supporting atomic transactions for allocation consistency.
* **External Connectivity:** Network access to the university SIS and Fee Management System interfaces.

### 2.5 Assumptions and Dependencies
All requirements in this SRS adhere to the **Proposed Academic Assumptions** established in [Project_Assumptions.md](../01_Project_Overview/Project_Assumptions.md):
* **Hostel Structure:** 4 hostels (H1, H2, H3, H4), 30 rooms per hostel, **120 rooms total**.
* **Room Distribution & Capacity:** 20 Single rooms (1 bed each = 20 beds), 60 Double rooms (2 beds each = 120 beds), and 40 Triple rooms (3 beds each = 120 beds), totaling **260 beds**.
* **Governance:** 1 warden per hostel; active SIS record required for eligibility; maximum 1 active room allocation per student; warden approval required for all allocations; fee collection remains external in the Fee Management System.
* **Dependencies:** Availability and data accuracy of the external SIS and Fee Management System.

### 2.6 Project Constraints
* Strict adherence to role-based access control and student data privacy.
* Database-level consistency during concurrent room allocation operations.
* Academic semester timeline and resource constraints.

---

## 3. Functional Requirements (FR-01 to FR-12)

### FR-01: User Authentication and Login
* **Requirement ID:** FR-01
* **Requirement Name:** User Authentication and Login
* **Detailed Requirement Statement:** The system shall authenticate users using unique credentials and establish a role-specific session for Students, Wardens, Administrators, and Maintenance Staff before granting access to protected functions.
* **Primary Actor:** All Users (Student, Warden, Administrator, Maintenance Staff)
* **Description:** Users must log in with valid credentials. Upon successful verification, the system identifies the user's assigned role and directs them to their authorized workspace. Users must also be able to log out to terminate their session.
* **Preconditions:** The user has an active account configured in SmartHostel with an assigned role.
* **Expected Outcome:** Authenticated users gain access strictly to functions permitted for their role; invalid credentials are rejected with an appropriate message.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR01-1`: Valid credentials grant access and load the dashboard corresponding to the user's assigned role.
  * `AC-FR01-2`: Invalid credentials are denied access without revealing whether the username or password was incorrect.
  * `AC-FR01-3`: Unauthenticated requests to any protected route or action are redirected or denied.
  * `AC-FR01-4`: Logging out invalidates the active session.
* **Verification Method:** Test

---

### FR-02: Student Information Management and SIS Integration
* **Requirement ID:** FR-02
* **Requirement Name:** Student Information Management and SIS Integration
* **Detailed Requirement Statement:** The system shall retrieve and synchronize student identity and active enrollment records from the University Student Information System (SIS) and maintain hostel-specific student profiles.
* **Primary Actor:** Administrator (with Student read access to own profile)
* **Description:** SmartHostel links each student profile to an authoritative SIS Student ID. Administrators can view and manage hostel-specific student records (such as residency status), while enrollment and core demographic data are verified against the SIS.
* **Preconditions:** The student exists in the University SIS, and the SIS interface is reachable.
* **Expected Outcome:** Student hostel profiles reflect accurate, SIS-verified identity and enrollment status without manual duplication of master academic data.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR02-1`: Searching or registering a student by Student ID retrieves verified name, contact details, and active enrollment status from the SIS.
  * `AC-FR02-2`: Students whose SIS status is inactive or graduated are flagged as ineligible for new room allocations.
  * `AC-FR02-3`: Students can view their own hostel profile information, while Administrators can view and manage hostel-specific profile records across students.
* **Verification Method:** Test and Demonstration

---

### FR-03: Hostel Management
* **Requirement ID:** FR-03
* **Requirement Name:** Hostel Management
* **Detailed Requirement Statement:** The system shall allow Administrators to create, view, update, and manage hostel records, including hostel identifiers, names, and assigned wardens.
* **Primary Actor:** Administrator
* **Description:** Administrators configure and maintain the university's residential hostels (e.g., H1, H2, H3, and H4) and assign the responsible Warden to each hostel.
* **Preconditions:** The user is authenticated as an Administrator.
* **Expected Outcome:** Hostel master records are accurately maintained and available for room configuration, allocation, and reporting.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR03-1`: Administrators can add a new hostel record with a unique hostel code/identifier and name.
  * `AC-FR03-2`: Administrators can update hostel details and assign or reassign a Warden to a hostel.
  * `AC-FR03-3`: Non-Administrator roles cannot create, modify, or delete hostel master records.
* **Verification Method:** Test

---

### FR-04: Room Management
* **Requirement ID:** FR-04
* **Requirement Name:** Room Management
* **Detailed Requirement Statement:** The system shall allow Administrators to create, view, update, and manage room records within each hostel, specifying room number, room type (Single, Double, or Triple), and bed capacity.
* **Primary Actor:** Administrator
* **Description:** Each room belongs to a configured hostel and has a defined type and fixed capacity (1 bed for Single, 2 beds for Double, 3 beds for Triple). Administrators manage room availability status (e.g., Available, Under Maintenance).
* **Preconditions:** The target hostel exists in the system, and the user is authenticated as an Administrator.
* **Expected Outcome:** Room inventory (120 rooms across 4 hostels, 260 beds total) is accurately defined and maintained for allocation and occupancy tracking.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR04-1`: Administrators can create rooms linked to a valid hostel with unique room numbers per hostel, valid room type, and matching bed capacity (1, 2, or 3).
  * `AC-FR04-2`: The system prevents reducing a room's capacity below its current number of active student occupants.
  * `AC-FR04-3`: Non-Administrator roles cannot create or modify room master definitions.
* **Verification Method:** Test

---

### FR-05: Student Accommodation Requests
* **Requirement ID:** FR-05
* **Requirement Name:** Student Accommodation Requests
* **Detailed Requirement Statement:** The system shall allow eligible students with an active SIS record to submit accommodation requests specifying their preferred hostel and room type, and to view the status of their requests.
* **Primary Actor:** Student
* **Description:** Prospective or returning eligible students submit an accommodation request. The system records the request with an initial status of *Pending* and makes it available for Warden review.
* **Preconditions:** The user is authenticated as a Student, has an active enrollment status in SIS, and does not already hold an active room allocation or an open pending request.
* **Expected Outcome:** A valid accommodation request is recorded and queued for review by the relevant Hostel Warden.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR05-1`: An eligible student without an active allocation can submit an accommodation request with preferred hostel and room type, receiving a *Pending* status.
  * `AC-FR05-2`: Students with an inactive SIS record are blocked from submitting accommodation requests.
  * `AC-FR05-3`: Students can view their submitted request and its current status (*Pending*, *Approved*, or *Rejected*).
* **Verification Method:** Test

---

### FR-06: Warden Approval and Rejection of Allocation Requests
* **Requirement ID:** FR-06
* **Requirement Name:** Warden Approval and Rejection of Allocation Requests
* **Detailed Requirement Statement:** The system shall allow Wardens to review pending accommodation requests for their assigned hostel and either approve a request by assigning an available room or reject the request with a recorded reason.
* **Primary Actor:** Warden
* **Description:** Wardens inspect incoming student requests alongside room availability and student fee/eligibility status. Approving a request creates an active room allocation; rejecting updates the request status to *Rejected*.
* **Preconditions:** The user is authenticated as a Warden, and at least one *Pending* accommodation request exists for their hostel.
* **Expected Outcome:** Requests are formally resolved as *Approved* (with a room assigned) or *Rejected*, and the student is able to view the updated status and room details.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR06-1`: Wardens can view all pending accommodation requests for their assigned hostel.
  * `AC-FR06-2`: Approving a request assigns the student to a specific room with available bed capacity and updates the request status to *Approved*.
  * `AC-FR06-3`: Rejecting a request requires a rejection reason and updates the request status to *Rejected* without occupying any bed.
  * `AC-FR06-4`: While reviewing an accommodation request, the Warden can view the student's latest verified fee status (`Paid`, `Pending`, `Overdue`, or an unavailable/unverified indicator) retrieved via FR-09; any institutional rule on whether `Pending` or `Overdue` status blocks approval is a proposed academic policy decision requiring university confirmation.
* **Verification Method:** Test and Demonstration

---

### FR-07: Prevention of Duplicate Active Room Allocations
* **Requirement ID:** FR-07
* **Requirement Name:** Prevention of Duplicate Active Room Allocations
* **Detailed Requirement Statement:** The system shall prevent any student from holding more than one active room allocation simultaneously and shall prevent assigning a student to any room whose active occupancy has reached its configured bed capacity.
* **Primary Actor:** System (triggered during Warden allocation approval)
* **Description:** Before finalizing any room allocation, SmartHostel validates both student uniqueness (no existing active allocation for that Student ID) and room capacity (current active occupants < room capacity).
* **Preconditions:** An allocation action is initiated for a student and target room.
* **Expected Outcome:** Duplicate student allocations and over-capacity room assignments are blocked with a clear validation error.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR07-1`: Attempting to approve an allocation for a student who already has an active room allocation is rejected by the system.
  * `AC-FR07-2`: Attempting to assign a student to a room that is already at full capacity (e.g., 1/1 Single, 2/2 Double, 3/3 Triple) is rejected by the system.
  * `AC-FR07-3`: Concurrent approval attempts for the last available bed in a room allow at most one allocation to succeed.
* **Verification Method:** Test

---

### FR-08: Room Availability and Occupancy Tracking
* **Requirement ID:** FR-08
* **Requirement Name:** Room Availability and Occupancy Tracking
* **Detailed Requirement Statement:** The system shall automatically update room occupancy counts upon allocation approval or check-out/vacating and provide real-time room availability and occupancy reports across hostels.
* **Primary Actor:** Warden, Administrator (with availability view for Students)
* **Description:** Whenever a student is allocated to or vacated from a room, occupied and vacant bed counts update immediately. Wardens monitor their hostel's occupancy, and Administrators view consolidated occupancy reports across all 4 hostels.
* **Preconditions:** Hostels, rooms, and allocations exist in the system.
* **Expected Outcome:** Occupancy figures (total beds, occupied beds, vacant beds) are always accurate and accessible for operational decisions and management reporting.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR08-1`: Approving an allocation increments the room's occupied bed count by 1 and decrements available beds by 1; vacating a room reverses this count.
  * `AC-FR08-2`: Wardens can view room-by-room occupancy for their hostel, and Administrators can view consolidated occupancy summaries across all hostels (H1–H4).
  * `AC-FR08-3`: Reported total capacity and occupied/vacant counts match active allocation records with zero discrepancy.
* **Verification Method:** Test and Inspection

---

### FR-09: Hostel Fee and Payment Status Tracking
* **Requirement ID:** FR-09
* **Requirement Name:** Hostel Fee and Payment Status Tracking
* **Detailed Requirement Statement:** The system shall retrieve, validate, and display student hostel fee payment statuses (*Paid*, *Pending*, or *Overdue*) from the external University Fee Management System without processing financial payments, editing invoices, or modifying the university's financial ledger.
* **Primary Actor:** Student, Warden, Administrator
* **Description:** SmartHostel queries or synchronizes fee status records from the external University Fee Management System and validates that each returned record matches the target Student ID and carries a recognized status (*Paid*, *Pending*, or *Overdue*). Students can check their own fee status, Wardens can view the latest verified fee status when reviewing accommodation requests, and Administrators can monitor fee compliance across hostels. Financial billing, invoice management, and payment collection remain exclusively within the Fee Management System.
* **Preconditions:** The student record is linked to the Fee Management System, and the integration interface is available.
* **Expected Outcome:** Authorized users have accurate, validated visibility into hostel fee statuses while missing or invalid records are safely flagged and financial transactions remain external.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR09-1`: SmartHostel validates that the fee status record returned by the Fee Management System belongs to the correct `Student ID` and has one of the recognized values (`Paid`, `Pending`, or `Overdue`), displaying the validated status and payment reference.
  * `AC-FR09-2`: Missing, malformed, mismatched, or unavailable fee information is flagged as unverified/unavailable and is never treated or displayed as `Paid`.
  * `AC-FR09-3`: Students can view only their own fee status; Wardens can view fee status for students under allocation review; Administrators can view fee status summaries across all students.
  * `AC-FR09-4`: SmartHostel contains no payment-processing, invoice-editing, or financial ledger modification functionality.
* **Verification Method:** Test and Inspection

---

### FR-10: Visitor Registration and Entry/Exit Tracking
* **Requirement ID:** FR-10
* **Requirement Name:** Visitor Registration and Entry/Exit Tracking
* **Detailed Requirement Statement:** The system shall record visitor registrations linked to a resident student, capturing visitor details along with entry and exit timestamps, and allow Wardens to monitor hostel visitor logs.
* **Primary Actor:** Student, Warden
* **Description:** Visitors entering a hostel are registered with their name, contact/identification reference, purpose of visit, the resident student being visited, and entry timestamp. When the visitor departs, the exit timestamp is recorded. Wardens can search and review visitor logs for their hostel.
* **Preconditions:** The visited student holds an active room allocation in the hostel.
* **Expected Outcome:** All hostel visitor entries and exits are digitally logged, traceable to a resident student, and auditable by Wardens and Administrators.
* **Priority:** Medium
* **Acceptance Criteria:**
  * `AC-FR10-1`: A visitor record requires visitor name, identification/contact reference, valid resident student, and entry timestamp.
  * `AC-FR10-2`: Recording a visitor's departure updates the record with an exit timestamp that is not earlier than the entry timestamp.
  * `AC-FR10-3`: Wardens can view and filter visitor logs for their assigned hostel by date, student, or active (not yet exited) status.
* **Verification Method:** Test

---

### FR-11: Complaint Registration and Tracking
* **Requirement ID:** FR-11
* **Requirement Name:** Complaint Registration and Tracking
* **Detailed Requirement Statement:** The system shall allow resident students to submit hostel or room maintenance complaints and track their status from submission through resolution.
* **Primary Actor:** Student (with Warden oversight)
* **Description:** Resident students submit complaints specifying the issue category (e.g., electrical, plumbing, furniture, cleanliness), description, and room/hostel context. Each complaint receives a unique tracking ID and initial status (*Submitted*), allowing students and Wardens to monitor progress.
* **Preconditions:** The user is authenticated as a Student and holds an active room allocation.
* **Expected Outcome:** Complaints are logged systematically with full status visibility, eliminating lost or untracked manual requests.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR11-1`: Only students with an active room allocation can submit a maintenance complaint, which is automatically linked to their hostel and room.
  * `AC-FR11-2`: Each submitted complaint is assigned a unique ID, submission timestamp, and initial status of *Submitted*.
  * `AC-FR11-3`: Students can view the current status (*Submitted*, *Assigned*, *In Progress*, *Resolved*) and resolution notes for their own complaints.
* **Verification Method:** Test

---

### FR-12: Complaint Assignment and Resolution by Maintenance Staff
* **Requirement ID:** FR-12
* **Requirement Name:** Complaint Assignment and Resolution by Maintenance Staff
* **Detailed Requirement Statement:** The system shall allow Wardens to assign submitted complaints to Maintenance Staff and allow Maintenance Staff to view assigned complaints, update work progress, and record resolution details.
* **Primary Actor:** Warden, Maintenance Staff
* **Description:** Wardens review *Submitted* complaints and assign them to an available Maintenance Staff member (status becomes *Assigned*). Assigned Maintenance Staff view their task queue, update status to *In Progress* while working, and record completion notes and timestamp when marking the complaint *Resolved*.
* **Preconditions:** A complaint exists in *Submitted* status (for assignment) or *Assigned*/*In Progress* status (for maintenance updates).
* **Expected Outcome:** Every complaint has clear ownership and an auditable resolution trail.
* **Priority:** High
* **Acceptance Criteria:**
  * `AC-FR12-1`: Wardens can assign a *Submitted* complaint to a Maintenance Staff user, changing its status to *Assigned*.
  * `AC-FR12-2`: Maintenance Staff can view only complaints assigned to them and can update status to *In Progress* or *Resolved* with resolution notes.
  * `AC-FR12-3`: Marking a complaint *Resolved* records a resolution timestamp and makes the updated status visible to the Student and Warden.
* **Verification Method:** Test and Demonstration

---

## 4. Non-Functional Requirements (NFR-01 to NFR-08)

All quantitative targets below are **proposed academic targets** realistic for a 260-bed university hostel environment and are not facts supplied in Case Study No. 167.

### NFR-01: Security and Authentication
* **Requirement ID:** NFR-01
* **Requirement Name:** Security and Authentication
* **Detailed Requirement Statement:** The system shall require authenticated access for all protected functions and store user passwords using a salted, adaptive cryptographic hashing algorithm.
* **Quality Attribute:** Security
* **Measurement / Metric:** 100% of protected endpoints/pages require a valid authenticated session; 0 plaintext or unsalted passwords stored in the database.
* **Acceptance Criteria:**
  * `AC-NFR01-1`: Unauthenticated access attempts to any protected function return an authentication challenge or denial.
  * `AC-NFR01-2`: Database inspection confirms all stored passwords use a salted adaptive hash (e.g., bcrypt or Argon2).
* **Verification Method:** Test and Inspection
* **Priority:** High

---

### NFR-02: Role-Based Access Control (RBAC)
* **Requirement ID:** NFR-02
* **Requirement Name:** Role-Based Access Control
* **Detailed Requirement Statement:** The system shall enforce explicit role-based permissions across the four user roles (Student, Warden, Administrator, Maintenance Staff) and deny 100% of unauthorized role-based access attempts.
* **Quality Attribute:** Security / Access Control
* **Measurement / Metric:** 100% of protected functions mapped to the 4 roles; 100% of unauthorized cross-role access attempts denied.
* **Acceptance Criteria:**
  * `AC-NFR02-1`: Automated or structured role-matrix tests across all 4 roles confirm that permitted actions succeed and all unauthorized actions are denied with an access-denied response.
  * `AC-NFR02-2`: Users cannot view or modify records outside their role scope (e.g., Students cannot access other students' fee/allocation records; Maintenance Staff cannot access fee or visitor records).
* **Verification Method:** Test and Inspection
* **Priority:** High

---

### NFR-03: Performance
* **Requirement ID:** NFR-03
* **Requirement Name:** Performance
* **Detailed Requirement Statement:** The system shall complete at least 95% of standard user requests (login, room availability lookup, allocation submission, complaint update, and occupancy report generation) within 3 seconds under a load of up to 100 concurrent users.
* **Quality Attribute:** Performance Efficiency
* **Measurement / Metric:** 95th-percentile (P95) response time $\le$ 3.0 seconds at $\le$ 100 concurrent users.
* **Acceptance Criteria:**
  * `AC-NFR03-1`: Load testing simulating 100 concurrent users executing standard read/write operations demonstrates that $\ge$ 95% of responses complete in $\le$ 3 seconds.
* **Verification Method:** Test (Load/Performance Testing)
* **Priority:** Medium

---

### NFR-04: Availability and Data Availability
* **Requirement ID:** NFR-04
* **Requirement Name:** Availability and Data Availability
* **Detailed Requirement Statement:** The system shall maintain at least 99.5% monthly operational and data availability during scheduled service minutes in the month, excluding pre-announced scheduled maintenance windows.
* **Quality Attribute:** Availability
* **Measurement / Metric:** Monthly Availability $\ge$ 99.5% over scheduled service minutes, where $\text{Scheduled Service Minutes} = \text{Total Monthly Minutes} - \text{Pre-Announced Scheduled Maintenance Minutes}$, and:  
  $$\text{Availability (\%)} = \left( \frac{\text{Scheduled Service Minutes} - \text{Unplanned Downtime Minutes}}{\text{Scheduled Service Minutes}} \right) \times 100$$  
  *(Unplanned Downtime Minutes includes only unplanned downtime occurring within Scheduled Service Minutes.)*
* **Acceptance Criteria:**
  * `AC-NFR04-1`: Health-check monitoring logs over a monthly evaluation period confirm $\text{Availability (\%)} \ge 99.5\%$, calculated from Scheduled Service Minutes (excluding pre-announced scheduled maintenance) and Unplanned Downtime Minutes occurring within that scheduled service period.
  * `AC-NFR04-2`: Core hostel data (allocations, occupancy, visitor logs, complaints) remains accessible throughout Scheduled Service Minutes during normal academic and evening hostel hours.
* **Verification Method:** Analysis and Inspection
* **Priority:** High

---

### NFR-05: Reliability and Data Integrity
* **Requirement ID:** NFR-05
* **Requirement Name:** Reliability and Data Integrity
* **Detailed Requirement Statement:** The system shall preserve referential and transactional integrity across room allocations and occupancy counts, ensuring zero duplicate active allocations and zero capacity overruns even under concurrent requests.
* **Quality Attribute:** Reliability / Data Integrity
* **Measurement / Metric:** 0 duplicate active allocations per student; 0 rooms exceeding configured capacity; 100% consistency between active allocation records and room occupancy counts.
* **Acceptance Criteria:**
  * `AC-NFR05-1`: Concurrency testing with simultaneous allocation approvals for the same student or the last bed in a room results in 0 duplicate allocations and 0 capacity violations.
  * `AC-NFR05-2`: Database constraints prevent orphan allocations, negative occupancy counts, or mismatched room capacities.
* **Verification Method:** Test and Inspection
* **Priority:** High

---

### NFR-06: Usability and Accessibility
* **Requirement ID:** NFR-06
* **Requirement Name:** Usability and Accessibility
* **Detailed Requirement Statement:** The system shall provide role-tailored web interfaces with clear navigation, inline input validation, and understandable feedback messages for all four user roles.
* **Quality Attribute:** Usability
* **Measurement / Metric:** $\ge$ 90% task completion rate in a structured usability evaluation across representative users of all 4 roles without external assistance.
* **Acceptance Criteria:**
  * `AC-NFR06-1`: In a practical usability test with representative users (Student, Warden, Administrator, Maintenance Staff) performing core tasks (requesting a room, approving a request, registering a visitor, updating a complaint), at least 90% of tasks are completed successfully without facilitator intervention.
  * `AC-NFR06-2`: Form validation errors clearly identify the invalid field and corrective action.
* **Verification Method:** Demonstration and Test
* **Priority:** Medium

---

### NFR-07: Backup and Recovery
* **Requirement ID:** NFR-07
* **Requirement Name:** Backup and Recovery
* **Detailed Requirement Statement:** The system shall perform automated daily backups of the hostel database and support full service restoration within a Recovery Time Objective (RTO) of 4 hours and a Recovery Point Objective (RPO) of 24 hours.
* **Quality Attribute:** Recoverability / Maintainability
* **Measurement / Metric:** Backup frequency = 1 per 24 hours; RPO $\le$ 24 hours; RTO $\le$ 4 hours.
* **Acceptance Criteria:**
  * `AC-NFR07-1`: Automated backup logs confirm daily backup completion.
  * `AC-NFR07-2`: A documented recovery drill restores the database and application from a backup within $\le$ 4 hours with data loss no greater than 24 hours.
* **Verification Method:** Inspection and Demonstration
* **Priority:** Medium

---

### NFR-08: Interoperability and Integration
* **Requirement ID:** NFR-08
* **Requirement Name:** Interoperability and Integration
* **Detailed Requirement Statement:** The system shall exchange student eligibility data with the University Student Information System (SIS) and fee status data with the University Fee Management System while handling external integration failures gracefully without corrupting local records.
* **Quality Attribute:** Interoperability
* **Measurement / Metric:** 100% of SIS/Fee integration timeouts or errors are logged and handled without partial writes or local data corruption.
* **Acceptance Criteria:**
  * `AC-NFR08-1`: When simulated SIS or Fee Management System endpoints are unavailable or return errors, SmartHostel displays a clear status message, logs the failure, and preserves existing local records intact.
  * `AC-NFR08-2`: Valid responses from SIS and Fee Management System accurately update SmartHostel's student eligibility and fee status views.
* **Verification Method:** Test
* **Priority:** High

---

## 5. External Interface Requirements

### 5.1 User Interface Requirements
* **Role-Specific Dashboards:** Each of the four user roles receives a dedicated navigation menu and dashboard tailored to their authorized tasks.
* **Responsive Web Layout:** Accessible on standard desktop/laptop screen resolutions without requiring horizontal scrolling for primary workflows.
* **Clear Feedback:** Confirmation prompts for critical actions (e.g., approving/rejecting allocations, marking complaints resolved) and clear error messages for validation failures.

### 5.2 Student Information System (SIS) Integration
* **Direction:** Primarily inbound to SmartHostel (read-only synchronization/lookup).
* **Data Exchanged:** Student ID, full name, contact information, program/year, and active enrollment status.
* **Purpose:** Ensures only active university students can request/hold hostel rooms and eliminates manual re-entry of student master data.
* **Boundary Note:** Specific university API protocols and authentication tokens are not invented in this SRS and will be finalized with SIS representatives prior to implementation.

### 5.3 Fee Management System Integration
* **Direction:** Inbound fee status to SmartHostel; optional outbound residency confirmation if required by university billing.
* **Data Exchanged:** Student ID, hostel fee status (*Paid*, *Pending*, *Overdue*), payment reference ID, and last verification timestamp.
* **Purpose:** Enables Wardens, Administrators, and Students to verify hostel fee compliance without SmartHostel handling financial transactions.
* **Boundary Note:** Billing, invoicing, and payment collection remain exclusively inside the University Fee Management System.

---

## 6. Business Rules

The following operational rules govern SmartHostel behavior and directly support FR-01 through FR-12:

| Rule ID | Business Rule | Supported Requirements |
| :--- | :--- | :--- |
| **BR-01** | A student must hold an active enrollment status in the University SIS to apply for or retain hostel accommodation. | FR-02, FR-05 |
| **BR-02** | A student cannot hold more than one active room allocation at any given time. | FR-05, FR-07, NFR-05 |
| **BR-03** | Every room allocation requires explicit review and approval by an assigned Hostel Warden. | FR-06 |
| **BR-04** | Room occupancy must never exceed the configured bed capacity (Single: 1, Double: 2, Triple: 3). | FR-04, FR-07, FR-08, NFR-05 |
| **BR-05** | Only authenticated users may access SmartHostel, and actions are strictly restricted by role. | FR-01, NFR-01, NFR-02 |
| **BR-06** | Hostel fee collection and financial accounting remain external to SmartHostel; SmartHostel only tracks fee status. | FR-09, NFR-08 |
| **BR-07** | Every visitor record must be linked to an active resident student and capture both entry and exit timestamps. | FR-10 |
| **BR-08** | Every maintenance complaint must follow a trackable status lifecycle (*Submitted* → *Assigned* → *In Progress* → *Resolved*). | FR-11, FR-12 |

---

## 7. Requirement Prioritization (MoSCoW)

| Priority Category | Requirements Included | Rationale |
| :--- | :--- | :--- |
| **Must Have** | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09, FR-11, FR-12; NFR-01, NFR-02, NFR-04, NFR-05, NFR-08 | Core capabilities directly addressing duplicate allocations, occupancy tracking, complaint resolution, fee visibility, SIS/FMS integration, and security/integrity. |
| **Should Have** | FR-10; NFR-03, NFR-06, NFR-07 | Essential operational support (visitor entry/exit logs) and quality targets (performance, usability, daily backup/recovery). |
| **Could Have** | Extended filtering/export formatting on management reports within existing modules | Minor reporting conveniences that do not alter core scope. |
| **Won't Have (This Release)** | Payroll, exams, library, academic attendance, transport, cafeteria, AI allocation, biometrics, mobile apps, payment gateway | Explicitly out of scope per Case Study No. 167 and [Project_Scope.md](../01_Project_Overview/Project_Scope.md). |

---

## 8. Acceptance and Verification

All 12 Functional Requirements and 8 Non-Functional Requirements will be evaluated during **Phase 5 (Testing and Quality Assurance)** using the verification methods specified in Sections 3 and 4:
* **Test:** Executing structured test cases (functional, concurrency, RBAC, load, and integration-failure tests) against defined acceptance criteria.
* **Inspection:** Reviewing database constraints, password hashing configurations, backup logs, and system boundaries.
* **Demonstration:** Observing end-to-end user workflows (e.g., Warden approval, Maintenance Staff resolution, usability tasks).
* **Analysis:** Evaluating uptime/availability logs against the 99.5% monthly availability formula.

*(Note: No tests have been executed in Phase 2; formal test plans, test cases, and defect logs will be produced in Phase 5.)*
