# Project Assumptions: SmartHostel

**Case Study Number:** 167  
**Project Title:** SmartHostel – University Hostel and Accommodation Management System  

> **Important Notice:** Case Study No. 167 specifies the problem statement and high-level considerations but does not supply university-specific numerical figures (such as exact hostel counts or room totals). All numerical figures and operational baselines below are **Proposed Academic Assumptions** established to create a small, manageable, and mathematically consistent university environment for requirements engineering, UML modeling, estimation, and testing in subsequent phases. They must not be interpreted as facts supplied by an actual university.

---

## 1. Summary of Hostel & Capacity Model (Proposed Academic Assumptions)

The university residential setup is modeled with **4 hostels** containing **30 rooms each** (**120 rooms total**) and a **total accommodation capacity of 260 beds**.

| Hostel Identifier | Single Rooms (1 bed) | Double Rooms (2 beds) | Triple Rooms (3 beds) | Total Rooms | Total Capacity (Beds) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Hostel 1 (H1)** | 5 (5 beds) | 15 (30 beds) | 10 (30 beds) | 30 | 65 |
| **Hostel 2 (H2)** | 5 (5 beds) | 15 (30 beds) | 10 (30 beds) | 30 | 65 |
| **Hostel 3 (H3)** | 5 (5 beds) | 15 (30 beds) | 10 (30 beds) | 30 | 65 |
| **Hostel 4 (H4)** | 5 (5 beds) | 15 (30 beds) | 10 (30 beds) | 30 | 65 |
| **Total (4 Hostels)** | **20 (20 beds)** | **60 (120 beds)** | **40 (120 beds)** | **120** | **260** |

**Mathematical Consistency Verification:**
* **Total Hostels:** 4
* **Rooms per Hostel:** $5 + 15 + 10 = 30$ rooms
* **Total Rooms:** $4 \times 30 = 120$ rooms ($20 + 60 + 40 = 120$)
* **Beds per Hostel:** $(5 \times 1) + (15 \times 2) + (10 \times 3) = 5 + 30 + 30 = 65$ beds
* **Total Capacity:** $4 \times 65 = 260$ beds ($20 + 120 + 120 = 260$)

---

## 2. Detailed Proposed Academic Assumptions

### 2.1 Number of Hostels
* **Assumption:** The university operates **4 residential hostels** (H1, H2, H3, and H4).
* **Reasoning:** Case Study No. 167 states that *"a university manages several hostels."* Four hostels represent a realistic multi-hostel environment that is large enough to require centralized occupancy tracking and warden-level segregation, yet small enough for clean academic modeling and testing.

### 2.2 Number of Rooms
* **Assumption:** Each hostel contains **30 rooms**, resulting in **120 rooms** across the university.
* **Reasoning:** Thirty rooms per hostel provides sufficient room inventory to demonstrate room availability queries, occupancy reporting, and multi-room allocation workflows without introducing unnecessary data volume.

### 2.3 Total Accommodation Capacity
* **Assumption:** The total residential capacity across all 4 hostels is **260 students (260 beds)**, with **65 beds per hostel**.
* **Reasoning:** A capacity of 260 beds directly follows from the room-type distribution below and provides a realistic, manageable resident population for an academic case study.

### 2.4 Available Room Types
* **Assumption:** Three standard room types are offered in every hostel: **Single-Occupancy**, **Double-Occupancy**, and **Triple-Occupancy**.
* **Reasoning:** Offering three distinct room types reflects typical university hostel accommodations and allows accommodation requests, room filtering, and fee-tier associations to be modeled realistically.

### 2.5 Room Capacity
* **Assumption:**
  * **Single-Occupancy Room:** Capacity of **1 student** (20 rooms total = 20 beds).
  * **Double-Occupancy Room:** Capacity of **2 students** (60 rooms total = 120 beds).
  * **Triple-Occupancy Room:** Capacity of **3 students** (40 rooms total = 120 beds).
* **Reasoning:** Defining fixed per-room bed capacities enables deterministic validation so SmartHostel can prevent over-allocation (assigning more students than a room's capacity) and compute exact vacant beds per room and hostel.

### 2.6 User Roles
* **Assumption:** SmartHostel supports **4 distinct system user roles** as specified in Case Study No. 167:
  1. **Students** (up to 260 resident students, plus eligible student applicants)
  2. **Wardens** (assumed 1 primary warden per hostel = 4 wardens)
  3. **Administrators** (assumed 2–3 central hostel administrators)
  4. **Maintenance Staff** (assumed 4–8 maintenance technicians/personnel)
* **Reasoning:** Keeps user management strictly aligned with the four roles mandated by the case study while providing realistic staffing counts for operational workflows.

### 2.7 Student Eligibility
* **Assumption:** Only currently enrolled, active university students whose records are verified via the external **Student Information System (SIS)** are eligible to apply for hostel accommodation. Each eligible student may hold **at most one active room allocation** at any time.
* **Reasoning:** Prevents unauthorized or graduated/inactive individuals from occupying hostel beds and directly enforces the case study requirement to eliminate duplicate room assignments.

### 2.8 Room Allocation Approval
* **Assumption:** Students submit accommodation requests specifying preferred hostel/room type, but **no room is assigned automatically without Warden approval**. A Warden reviews the request, checks room availability and eligibility/fee preconditions, and approves or rejects the allocation.
* **Reasoning:** Matches the governance model required by the case study (Wardens review and approve/reject allocations) and ensures human oversight before occupancy counts are updated.

### 2.9 Fee Management
* **Assumption:** Official hostel fee calculation, invoicing, payment collection, and financial accounting are performed by the external **University Fee Management System**. SmartHostel tracks hostel fee **status** (e.g., *Paid*, *Pending*, *Overdue*) synchronized or retrieved from the Fee Management System.
* **Reasoning:** Respects the external system boundary specified in the case study while enabling wardens and administrators to verify fee status during allocation and residency monitoring.

### 2.10 Visitor Registration
* **Assumption:** All non-resident visitors entering a hostel must be registered in SmartHostel with visitor identity details, the resident student being visited, and entry/exit timestamps. Visitor registration is permitted for students/hostel desk workflow as authorized and is monitored by Wardens.
* **Reasoning:** Replaces paper visitor registers with traceable digital logs linked to resident students, addressing the fragmented visitor record problem in the case study.

### 2.11 Complaint Handling
* **Assumption:** Only resident students with an active room allocation may submit hostel/room maintenance complaints. Submitted complaints follow a structured lifecycle: **Submitted → Reviewed (Warden) → Assigned (Maintenance Staff) → In Progress → Resolved**.
* **Reasoning:** Establishes clear accountability across Students, Wardens, and Maintenance Staff so complaints are neither lost nor left unaddressed.

### 2.12 System Availability
* **Assumption:** SmartHostel is an internal web-based university application expected to be accessible continuously during standard academic, administrative, and evening hostel hours, with scheduled maintenance windows outside peak usage. Specific uptime targets and response-time thresholds will be formally defined as Non-Functional Requirements (NFRs) in Phase 2.
* **Reasoning:** Avoids inventing arbitrary numerical SLA guarantees in Phase 1 while acknowledging the operational need for reliable daily access.

---

## 3. Consistency Rule

All assumptions documented here—especially the **4 hostels, 120 rooms, 260-bed capacity, 3 room types, and 4 user roles**—must remain consistent across Phase 2 (Requirements Engineering), Phase 3 (UML & System Design), Phase 4 (COCOMO & Project Planning), and Phase 5 (Testing & QA).
