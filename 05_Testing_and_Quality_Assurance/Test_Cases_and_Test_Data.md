# Test Cases and Test Data: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 5 – Testing and Quality Assurance  

> **Execution Notice:** SmartHostel has not yet been implemented. All **53 test cases** below are designed for future execution. Every test case has `Actual Result = Not Executed` and `Status = Not Executed`.

---

## 1. Authentication and RBAC (`TC-AUTH-001` to `TC-AUTH-008`)

| Test Case ID | Req ID | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-AUTH-001** | FR-01 | Valid login for all 4 roles | Active test accounts exist | `USR-STU-01`, `USR-WRD-H1`, `USR-ADM-01`, `USR-MNT-01` + valid passwords | 1. Open login page. 2. Enter valid credentials. 3. Submit. | Authenticated session created; user directed to role-specific dashboard. | Not Executed | Not Executed | High |
| **TC-AUTH-002** | FR-01 | Invalid password login | Active user exists | `USR-STU-01` + wrong password | 1. Enter valid username and wrong password. 2. Submit. | Login denied with generic error; no session created. | Not Executed | Not Executed | High |
| **TC-AUTH-003** | FR-01 | Invalid username login | Login page accessible | `nonexistent_user` + any password | 1. Enter unknown username and password. 2. Submit. | Login denied with generic error without revealing username validity. | Not Executed | Not Executed | High |
| **TC-AUTH-004** | FR-01, NFR-01 | Unauthenticated access to protected route | User not logged in | Direct URL to `/warden/requests` | 1. Navigate directly to protected URL without session. | Access denied; redirected to login page. | Not Executed | Not Executed | High |
| **TC-AUTH-005** | NFR-02 | Student attempts to access another student's record | Logged in as `USR-STU-01` | Target: `STU-2027-002` allocation/fee | 1. Log in as `USR-STU-01`. 2. Request `STU-2027-002` details. | Access denied (`403 Forbidden`); no other student data exposed. | Not Executed | Not Executed | High |
| **TC-AUTH-006** | NFR-02 | Warden attempts to access another hostel's records | Logged in as `USR-WRD-H1` (Hostel H1) | Target: Hostel `H2` requests/logs | 1. Log in as `USR-WRD-H1`. 2. Attempt to view `H2` requests. | Access denied; Warden restricted to assigned hostel `H1`. | Not Executed | Not Executed | High |
| **TC-AUTH-007** | FR-12, NFR-02 | Maintenance Staff attempts to access unassigned complaint | Logged in as `USR-MNT-01` | Target: `CMP-002` (assigned to `USR-MNT-02`) | 1. Log in as `USR-MNT-01`. 2. Attempt to open `CMP-002`. | Access denied; only complaints assigned to `USR-MNT-01` are visible. | Not Executed | Not Executed | High |
| **TC-AUTH-008** | NFR-02 | Administrator university-wide access | Logged in as `USR-ADM-01` | Hostels `H1`–`H4` reports | 1. Log in as `USR-ADM-01`. 2. Open occupancy, fee, visitor, and complaint reports. | All university-wide reports across `H1`–`H4` load successfully. | Not Executed | Not Executed | High |

---

## 2. Hostel, Room & Accommodation Allocation (`TC-ROOM-001`–`003`, `TC-ALLOC-001`–`010`)

| Test Case ID | Req ID | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-ROOM-001** | FR-03 | Admin creates hostel and assigns Warden | Logged in as `USR-ADM-01` | Hostel `H1`, Warden `USR-WRD-H1` | 1. Open Hostel Management. 2. Create `H1` and assign `USR-WRD-H1`. | Hostel `H1` saved and linked to `USR-WRD-H1`. | Not Executed | Not Executed | High |
| **TC-ROOM-002** | FR-04 | Admin creates Single, Double, and Triple rooms | Hostel `H1` exists | `H1-101` (Single, 1), `H1-102` (Double, 2), `H1-103` (Triple, 3) | 1. Open Room Management. 2. Add rooms with types and capacities. | Rooms created with matching `bedCapacity` and `availableBeds`. | Not Executed | Not Executed | High |
| **TC-ROOM-003** | FR-04 | Admin prevented from reducing capacity below active occupancy | `H1-102` (Double) has 2 active occupants | New capacity = `1` | 1. Edit `H1-102`. 2. Attempt to change capacity to `1`. 3. Save. | System rejects update with validation error; capacity remains `2`. | Not Executed | Not Executed | High |
| **TC-ALLOC-001** | FR-05 | Valid accommodation request by SIS-active student | `STU-2027-001` active in SIS; no active allocation | Preferred: `H1`, `Double` | 1. Log in as `USR-STU-01`. 2. Submit request for `H1`, `Double`. | Request saved with `Pending` status; queued for `H1` Warden. | Not Executed | Not Executed | High |
| **TC-ALLOC-002** | FR-02, FR-05 | Inactive SIS student blocked from requesting | `STU-2027-004` has `Inactive` status in Mock SIS | Preferred: `H1`, `Single` | 1. Attempt accommodation request for `STU-2027-004`. | Request blocked with message indicating inactive SIS enrollment. | Not Executed | Not Executed | High |
| **TC-ALLOC-003** | FR-02 | Missing or invalid student info from SIS | `STU-9999-999` not in Mock SIS | Student ID: `STU-9999-999` | 1. Admin searches `STU-9999-999` or student attempts request. | System reports student not found in SIS; no profile/request created. | Not Executed | Not Executed | High |
| **TC-ALLOC-004** | FR-05, FR-06 | Pending request does not create active allocation before Warden approval | `REQ-001` submitted (`Pending`) | `REQ-001` (`STU-2027-001`) | 1. Submit `REQ-001`. 2. Check `RoomAllocation` and `H1` occupancy. | No `RoomAllocation` exists; `occupiedBeds` unchanged until Warden approves. | Not Executed | Not Executed | High |
| **TC-ALLOC-005** | FR-06 | Warden rejects accommodation request with reason | `REQ-002` is `Pending` in `H1` | Reason: `"No Single rooms available in H1"` | 1. Log in as `USR-WRD-H1`. 2. Reject `REQ-002` with reason. | Status updated to `Rejected`; reason saved; student notified; occupancy unchanged. | Not Executed | Not Executed | High |
| **TC-ALLOC-006** | FR-06, FR-08 | Warden approves accommodation request | `REQ-001` (`Pending`); `H1-102` has `availableBeds = 2` | `REQ-001`, Room `H1-102` | 1. Log in as `USR-WRD-H1`. 2. Approve `REQ-001` assigning `H1-102`. | `RoomAllocation` created (`Active`); `REQ-001` = `Approved`; `H1-102` `occupiedBeds = 1`, `availableBeds = 1`. | Not Executed | Not Executed | High |
| **TC-ALLOC-007** | FR-07 | Duplicate active allocation attempt blocked | `STU-2027-001` already has `Active` allocation in `H1-102` | New request/approval for `STU-2027-001` in `H1-103` | 1. Attempt to submit or approve a second active allocation for `STU-2027-001`. | System blocks action with duplicate-allocation error; only 1 active allocation exists. | Not Executed | Not Executed | High |
| **TC-ALLOC-008** | FR-07 | Room already at full capacity blocked | `H1-101` (Single, capacity 1) has `occupiedBeds = 1` | `REQ-003` (`STU-2027-003`) assigned to `H1-101` | 1. Warden attempts to approve `REQ-003` into full room `H1-101`. | System rejects assignment with room-capacity error; `occupiedBeds` stays `1`. | Not Executed | Not Executed | High |
| **TC-ALLOC-009** | FR-07, NFR-05 | Two concurrent approvals for the final available bed | `H1-101` (Single) has `availableBeds = 1`; `REQ-003` & `REQ-005` `Pending` | Simultaneous approval requests for `H1-101` | 1. Trigger concurrent approval calls for `REQ-003` and `REQ-005` targeting `H1-101`. | Exactly 1 succeeds; the second fails with capacity conflict; `occupiedBeds = 1`. | Not Executed | Not Executed | High |
| **TC-ALLOC-010** | FR-08 | Room occupancy updates on allocation and vacating | `STU-2027-001` active in `H1-102` (`1/2`) | Vacate `STU-2027-001` | 1. Close/vacate allocation for `STU-2027-001`. 2. Check `H1-102` and `H1` report. | Allocation marked closed; `H1-102` returns to `occupiedBeds = 0`, `availableBeds = 2`. | Not Executed | Not Executed | High |

---

## 3. Fee-Status Validation (`TC-FEE-001` to `TC-FEE-008`)

| Test Case ID | Req ID | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-FEE-001** | FR-09 | Valid `Paid` status retrieved and displayed | Mock FMS configured | `STU-2027-001` → `Paid`, Ref `PAY-1001` | 1. View fee status as Student or Warden. | Displays `Paid` and `PAY-1001` with verification timestamp. | Not Executed | Not Executed | High |
| **TC-FEE-002** | FR-09, FR-06 | Valid `Pending` status displayed without auto-rejection | Mock FMS returns `Pending` | `STU-2027-002` → `Pending` | 1. Warden reviews `REQ-002` for `STU-2027-002`. | Displays `Pending`; system does NOT auto-reject request. | Not Executed | Not Executed | High |
| **TC-FEE-003** | FR-09, FR-06 | Valid `Overdue` status displayed without auto-rejection | Mock FMS returns `Overdue` | `STU-2027-003` → `Overdue` | 1. Warden reviews `REQ-003` for `STU-2027-003`. | Displays `Overdue`; system does NOT auto-reject request. | Not Executed | Not Executed | High |
| **TC-FEE-004** | FR-09 | Missing fee record flagged unverified, never `Paid` | Mock FMS returns empty/404 | `STU-2027-005` → no record | 1. Query fee status for `STU-2027-005`. | Status displayed as `Unverified / Unavailable`; never treated as `Paid`. | Not Executed | Not Executed | High |
| **TC-FEE-005** | FR-09 | Malformed FMS response flagged unverified, never `Paid` | Mock FMS returns invalid status `"UNKNOWN"` | `STU-2027-001` → status `"UNKNOWN"` | 1. Trigger fee status sync for `STU-2027-001`. | Validation rejects unrecognized status; displayed as `Unverified`; never `Paid`. | Not Executed | Not Executed | High |
| **TC-FEE-006** | FR-09 | Mismatched Student ID in FMS response | Mock FMS returns record for `STU-2027-999` | Requested `STU-2027-001`, returned `STU-2027-999` | 1. Request fee status for `STU-2027-001`. | Mismatch detected and rejected; flagged `Unverified`; never `Paid`. | Not Executed | Not Executed | High |
| **TC-FEE-007** | FR-09, NFR-08 | External FMS unavailable / timeout | Mock FMS offline/timeout | `STU-2027-001` | 1. Trigger fee lookup while Mock FMS is down. | Graceful unavailable message shown; error logged; local records intact; never `Paid`. | Not Executed | Not Executed | High |
| **TC-FEE-008** | FR-09 | Fee visibility permissions & no ledger modification | Logged in as Student, Admin, Maintenance | `USR-STU-01`, `USR-ADM-01`, `USR-MNT-01` | 1. Check fee screens/APIs for each role. 2. Inspect UI/API for payment/edit actions. | Student sees own only; Admin sees summaries; Maintenance denied; no payment/edit functions exist. | Not Executed | Not Executed | High |

---

## 4. Visitor Registration (`TC-VIS-001` to `TC-VIS-007`)

| Test Case ID | Req ID | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-VIS-001** | FR-10 | Valid visitor registration linked to active resident | `STU-2027-001` is active resident in `H1` | Visitor `"Rahul Verma"`, ID `"ID-8821"`, Resident `STU-2027-001` | 1. Submit visitor registration with entry timestamp. | Visitor entry saved and linked to `STU-2027-001` in `H1`. | Not Executed | Not Executed | Medium |
| **TC-VIS-002** | FR-10 | Invalid or non-resident student ID rejected | `STU-2027-004` has no active allocation | Resident `STU-2027-004` | 1. Attempt to register visitor for `STU-2027-004`. | Rejected with validation error stating visited student is not an active resident. | Not Executed | Not Executed | Medium |
| **TC-VIS-003** | FR-10 | Missing required visitor details rejected | Active resident `STU-2027-001` | Blank visitor name or blank ID reference | 1. Submit visitor form with missing required fields. | Rejected with field-level validation errors; no record saved. | Not Executed | Not Executed | Medium |
| **TC-VIS-004** | FR-10 | Visitor entry timestamp recorded | Valid visitor registration | Entry: `2027-02-10 14:00` | 1. Record visitor entry. 2. View active visitor log. | Entry appears as active (no exit timestamp yet) with exact entry time. | Not Executed | Not Executed | Medium |
| **TC-VIS-005** | FR-10 | Visitor exit timestamp recorded | Active visitor entry `VIS-001` (`14:00`) | Exit: `2027-02-10 16:30` | 1. Record exit for `VIS-001` at `16:30`. | `VIS-001` updated with `exitTimestamp = 16:30`; no longer marked active. | Not Executed | Not Executed | Medium |
| **TC-VIS-006** | FR-10 | Inconsistent exit timestamp earlier than entry | `VIS-001` entry at `14:00` | Exit: `2027-02-10 13:00` | 1. Attempt to record exit at `13:00`. | Rejected with validation error (`exitTimestamp` cannot precede `entryTimestamp`). | Not Executed | Not Executed | Medium |
| **TC-VIS-007** | FR-10, NFR-02 | Unauthorized visitor record access denied | Logged in as `USR-MNT-01` or `USR-WRD-H2` | Target: `H1` visitor logs | 1. Attempt to view `H1` visitor logs as Maintenance Staff or `H2` Warden. | Access denied (`403 Forbidden`). | Not Executed | Not Executed | Medium |

---

## 5. Complaint Tracking (`TC-COMP-001` to `TC-COMP-009`)

| Test Case ID | Req ID | Test Scenario | Preconditions | Test Data | Execution Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-COMP-001** | FR-11 | Active resident creates complaint | `STU-2027-001` active in `H1-102` | Category `"Electrical"`, Desc `"Ceiling fan not working"` | 1. Log in as `USR-STU-01`. 2. Submit complaint. | Complaint saved with unique ID, `Submitted` status, and link to `H1-102`. | Not Executed | Not Executed | High |
| **TC-COMP-002** | FR-11 | Student views own complaint status | `CMP-001` submitted by `STU-2027-001` | `CMP-001` | 1. Log in as `USR-STU-01`. 2. Open My Complaints. | Displays `CMP-001`, current status, and resolution notes when resolved. | Not Executed | Not Executed | High |
| **TC-COMP-003** | FR-11, NFR-02 | Student attempts to view another student's complaint | `CMP-002` belongs to `STU-2027-002` | `USR-STU-01` requesting `CMP-002` | 1. Log in as `USR-STU-01`. 2. Request `CMP-002`. | Access denied (`403 Forbidden`). | Not Executed | Not Executed | High |
| **TC-COMP-004** | FR-11, FR-12 | Warden views complaints in assigned hostel | `CMP-001` in `H1`; `CMP-003` in `H2` | `USR-WRD-H1` | 1. Log in as `USR-WRD-H1`. 2. Open Hostel Complaints. | Shows `CMP-001` (`H1`); excludes `CMP-003` (`H2`). | Not Executed | Not Executed | High |
| **TC-COMP-005** | FR-12 | Warden assigns complaint to Maintenance Staff | `CMP-001` in `Submitted` status | Assign to `USR-MNT-01` | 1. Log in as `USR-WRD-H1`. 2. Assign `CMP-001` to `USR-MNT-01`. | Status transitions to `Assigned`; `CMP-001` appears in `USR-MNT-01` queue. | Not Executed | Not Executed | High |
| **TC-COMP-006** | FR-12 | Maintenance Staff views assigned complaint | `CMP-001` assigned to `USR-MNT-01` | `USR-MNT-01` | 1. Log in as `USR-MNT-01`. 2. View assigned tasks. | `CMP-001` displayed with hostel `H1`, room `H1-102`, and issue details. | Not Executed | Not Executed | High |
| **TC-COMP-007** | FR-12 | Maintenance Staff updates progress and records resolution | `CMP-001` in `Assigned` status | `In Progress` → `Resolved`, Notes: `"Replaced capacitor"` | 1. Update status to `In Progress`. 2. Record notes and mark `Resolved`. | Status updates to `Resolved` with timestamp and notes visible to Student & Warden. | Not Executed | Not Executed | High |
| **TC-COMP-008** | FR-12 | Invalid complaint status transition rejected | `CMP-001` in `Submitted` (unassigned) | Attempt direct `Submitted` → `Resolved` | 1. Attempt to mark unassigned `Submitted` complaint directly as `Resolved`. | Transition rejected; complaint must follow `Submitted → Assigned → In Progress → Resolved`. | Not Executed | Not Executed | Medium |
| **TC-COMP-009** | FR-11 | Missing complaint info rejected | `USR-STU-01` logged in | Blank description | 1. Submit complaint with empty description. | Rejected with validation error; no complaint saved. | Not Executed | Not Executed | Medium |

---

## 6. Non-Functional Test Cases (`TC-NFR-001` to `TC-NFR-008`)

| Test Case ID | Req ID | Test Scenario | Preconditions | Test Data / Target | Execution Steps | Expected Result | Actual Result | Status | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-NFR-001** | NFR-01 | Password hashing & auth enforcement | Staging DB accessible | All user accounts | 1. Inspect password column in DB. 2. Probe protected routes without auth. | 100% passwords use salted adaptive hash (bcrypt/Argon2); 0 plaintext; unauth denied. | Not Executed | Not Executed | High |
| **TC-NFR-002** | NFR-02 | Full 4-role RBAC permission matrix | Test accounts for all 4 roles | Protected endpoints across all modules | 1. Execute automated/matrix test for every endpoint × all 4 roles. | 100% authorized actions succeed; 100% unauthorized attempts denied. | Not Executed | Not Executed | High |
| **TC-NFR-003** | NFR-03 | Performance under 100 concurrent users | Staging environment + load tool | 100 virtual concurrent users | 1. Run load script executing login, availability, request, complaint, and report calls. | $\ge 95\%$ of standard requests complete within $\le 3.0$ seconds. | Not Executed | Not Executed | Medium |
| **TC-NFR-004** | NFR-04 | Monthly availability calculation | Health-check logs over evaluation period | Scheduled Service Minutes & Unplanned Downtime | 1. Compute $\frac{\text{Scheduled Service Min} - \text{Unplanned Downtime}}{\text{Scheduled Service Min}} \times 100$. | Availability $\ge 99.5\%$ over scheduled service minutes. | Not Executed | Not Executed | High |
| **TC-NFR-005** | NFR-05 | Concurrency & referential data integrity | Staging DB with 120 rooms / 260 beds | Concurrent allocation stress batch | 1. Run parallel allocation batches. 2. Audit DB for duplicates/overruns. | 0 duplicate active allocations; 0 rooms > capacity; 100% occupancy match. | Not Executed | Not Executed | High |
| **TC-NFR-006** | NFR-06 | Usability & accessibility evaluation | Representative users for 4 roles | Core task checklist per role | 1. Observe users performing core tasks without assistance. | $\ge 90\%$ unassisted task completion; clear inline validation errors. | Not Executed | Not Executed | Medium |
| **TC-NFR-007** | NFR-07 | Daily backup & recovery drill | Automated daily backup configured | Backup snapshot < 24h old | 1. Simulate DB loss. 2. Restore from latest daily backup. | Full restoration completed within $\text{RTO} \le 4\text{h}$ and $\text{RPO} \le 24\text{h}$. | Not Executed | Not Executed | Medium |
| **TC-NFR-008** | NFR-08 | External SIS/FMS failure resilience | Mock SIS & FMS toggled offline/error | Timeout & 500 error responses | 1. Trigger SIS/FMS calls during simulated outage. 2. Inspect logs & DB. | Clear error shown, failure logged, zero local data corruption. | Not Executed | Not Executed | High |

---

## 7. Fictional Test Data & Reset Strategy

All test data below is **strictly fictional** for staging/QA use only:

* **Role Accounts:** `USR-STU-01` (`STU-2027-001`), `USR-STU-02` (`STU-2027-002`), `USR-WRD-H1` (Hostel H1), `USR-WRD-H2` (Hostel H2), `USR-ADM-01` (Admin), `USR-MNT-01` & `USR-MNT-02` (Maintenance).
* **Sample Students (Mock SIS):** `STU-2027-001` (Aarav Sharma, Active), `STU-2027-002` (Priya Nair, Active), `STU-2027-003` (Rohan Das, Active), `STU-2027-004` (Meera Iyer, Inactive), `STU-2027-005` (Kabir Khan, Active).
* **Sample Hostels & Rooms:** `H1`–`H4` seeded per baseline (30 rooms/hostel = 120 rooms, 260 beds); primary test rooms `H1-101` (Single, 1), `H1-102` (Double, 2), `H1-103` (Triple, 3).
* **Sample Mock FMS Payloads:** `STU-2027-001` (`Paid`, `PAY-1001`), `STU-2027-002` (`Pending`), `STU-2027-003` (`Overdue`), `STU-2027-005` (Missing/404).
* **Reset & Reuse Strategy:** Before each test suite run, the staging database is restored to a clean baseline seed script (4 hostels, 120 rooms, 0 allocations, 0 visitors, 0 complaints) so concurrency and regression tests remain repeatable.
