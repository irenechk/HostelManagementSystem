# System Design Review: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 3 – System Design and UML  
**Status:** Complete (Historical Phase 3 Review — Phases 4–7 subsequently completed)  

---

## 1. Phase Overview

Phase 3 translates the approved **Phase 1** project foundation and **Phase 2** Software Requirements Specification (`FR-01`–`FR-12`, `NFR-01`–`NFR-08`) into the four UML design deliverables mandated by **Case Study No. 167**: a Use Case Diagram, a Class Diagram, a Room Allocation Activity Diagram, and a Room Allocation Sequence Diagram. No software implementation, database deployment, or Phase 4+ project management artifacts were started in this phase.

---

## 2. UML Deliverables

| # | Deliverable | File Location |
| :---: | :--- | :--- |
| 1 | **Use Case Diagram** | [Use_Case_Diagram.md](./UML_Diagrams/Use_Case_Diagram.md) |
| 2 | **Class Diagram** | [Class_Diagram.md](./UML_Diagrams/Class_Diagram.md) |
| 3 | **Room Allocation Activity Diagram** | [Room_Allocation_Activity_Diagram.md](./UML_Diagrams/Room_Allocation_Activity_Diagram.md) |
| 4 | **Room Allocation Sequence Diagram** | [Room_Allocation_Sequence_Diagram.md](./UML_Diagrams/Room_Allocation_Sequence_Diagram.md) |

---

## 3. Design Decisions

* **Four User Roles & Inheritance (`User` Hierarchy):** In the Class Diagram, `Student`, `Warden`, `Administrator`, and `MaintenanceStaff` inherit shared authentication attributes (`userId`, `passwordHash`, `role`, `accountStatus`) from `User`, while encapsulating role-specific operations. Across all four diagrams, responsibilities remain strictly separated.
* **Core Accommodation Structure:** `Hostel` contains `Room` instances (4 hostels, 30 rooms each = 120 rooms, 260 beds). A `Student` submits `AccommodationRequest` records, which a `Warden` reviews. Only after Warden approval is a `RoomAllocation` created linking the `Student` to a `Room`.
* **Duplicate Allocation & Capacity Constraints:** Standard UML multiplicity (`0..*`) allows historical allocations per student and multiple occupants per room. To prevent ambiguity, explicit business constraints are modeled as UML notes on `RoomAllocation`, reinforced by pre-screening checks and a final atomic validation step immediately before commitment in both the Activity and Sequence Diagrams.
* **SIS & Fee Management Integrations:** `UniversitySIS` and `UniversityFeeManagementSystem` are modeled outside the SmartHostel system boundary and accessed through dedicated integration interfaces (`SISIntegration`, `FeeManagementIntegration`). Fee validation checks `Student ID` alignment and recognized statuses (`Paid`, `Pending`, `Overdue`), flagging missing or invalid records as *Unverified/Unavailable* (never `Paid`).
* **Complaints & Visitors:** `Complaint` models the approved lifecycle (*Submitted* → *Reviewed by Warden* → *Assigned* → *In Progress* → *Resolved*) across `Student`, `Warden`, and `MaintenanceStaff`. `Visitor` and `VisitorEntry` capture visitor identity, entry/exit timestamps, and resident `Student` association.
* **Role-Based Access Reflection:** Every use case in the Use Case Diagram is bound to specific authorized actor(s), and authentication/role verification is the entry gate in the Activity and Sequence Diagrams.

---

## 4. Requirement Coverage (SRS to UML Traceability)

*(Note: UML diagrams represent structural and behavioral design support for requirements; they do not implement or verify NFR runtime targets.)*

| Req ID | Requirement Summary | Use Case Diagram | Class Diagram | Activity Diagram | Sequence Diagram | Design Support Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **FR-01** | User authentication & login | Yes | Yes | Yes | Yes | `Log In` use case; `User.login()`; `Authentication Service` gate. |
| **FR-02** | Student info & SIS integration | Yes | Yes | Yes | Yes | `University SIS` actor; `SISIntegration`; SIS eligibility check. |
| **FR-03** | Hostel management | Yes | Yes | — | — | `Manage Hostel Records` use case; `Administrator` & `Hostel` class. |
| **FR-04** | Room management | Yes | Yes | — | — | `Manage Room Records` use case; `Room` class with `bedCapacity`. |
| **FR-05** | Student accommodation requests | Yes | Yes | Yes | Yes | `Submit Accommodation Request`; `AccommodationRequest`; request flow. |
| **FR-06** | Warden approval/rejection | Yes | Yes | Yes | Yes | `Approve`/`Reject` use cases; `Warden` methods; mandatory decision step. |
| **FR-07** | Prevent duplicate allocations | Yes | Yes | Yes | Yes | `<<include>>` validation; `RoomAllocation` constraints; final atomic check. |
| **FR-08** | Room availability & occupancy | Yes | Yes | Yes | Yes | `Check Room Availability`; `Room.updateOccupancy()`; bed count updates. |
| **FR-09** | Fee validation & status tracking | Yes | Yes | Yes | Yes | `Validate Returned Fee Records`; `FeeStatus`; `FeeManagementIntegration`. |
| **FR-10** | Visitor registration & logs | Yes | Yes | — | — | `Register Visitor` / `Record Entry/Exit`; `Visitor` & `VisitorEntry`. |
| **FR-11** | Complaint registration & tracking | Yes | Yes | — | — | `Submit` / `Track Complaint`; `Complaint` class & `Student` association. |
| **FR-12** | Complaint assignment & resolution | Yes | Yes | — | — | `Assign`/`Update`/`Resolve` use cases; `Warden` & `MaintenanceStaff`. |
| **NFR-01** | Security & authentication | Yes | Yes | Yes | Yes | Design supports via `User.passwordHash`, `Log In`, and `Authentication Service`. |
| **NFR-02** | Role-Based Access Control | Yes | Yes | Yes | Yes | Design supports via actor-scoped use cases, `User.role`, and role verification. |
| **NFR-03** | Performance | — | — | — | Yes | Design supports via lightweight pre-checks before Warden routing. |
| **NFR-04** | Availability & data availability | — | — | — | — | Operational target; supported structurally by decoupled external calls. |
| **NFR-05** | Reliability & data integrity | Yes | Yes | Yes | Yes | Design supports via `RoomAllocation` constraints and final atomic check. |
| **NFR-06** | Usability & accessibility | Yes | — | Yes | Yes | Design supports via clear user feedback/error notices in UI flows. |
| **NFR-07** | Backup & recovery | — | — | — | — | Operational/infrastructure concern; outside UML behavioral scope. |
| **NFR-08** | Interoperability & integration | Yes | Yes | Yes | Yes | Design supports via `SISIntegration`, `FeeManagementIntegration`, and Alt 4 handling. |

---

## 5. Consistency Verification

| Check | Status | Notes |
| :--- | :---: | :--- |
| 4 hostels, 120 rooms, 260 beds unchanged | Passed | Preserved in design notes and `Hostel`/`Room` semantics. |
| All 4 user roles represented | Passed | Student, Warden, Administrator, Maintenance Staff across diagrams. |
| All 12 FRs and 8 NFRs unchanged | Passed | Phase 2 SRS and RTM remain unmodified. |
| Every allocation requires Warden approval | Passed | Enforced in Activity and Sequence Diagrams. |
| Duplicate active allocations prevented | Passed | Modeled in Class constraints, Activity, and Sequence Diagrams. |
| Room capacity cannot be exceeded | Passed | Enforced via `bedCapacity` and final validation check. |
| Fee status validation represented correctly | Passed | Student ID & status check; missing/invalid marked Unverified (never `Paid`). |
| SIS and FMS remain external systems | Passed | Modeled outside system boundary via integration interfaces. |
| Visitor registration & entry/exit represented | Passed | Covered in Use Case and Class Diagrams (`Visitor`, `VisitorEntry`). |
| Complaint assignment & resolution represented | Passed | Covered in Use Case and Class Diagrams (`Complaint`, `MaintenanceStaff`). |
| No unsupported business rules introduced | Passed | No auto-rejection on `Pending`/`Overdue` fees; policy left for confirmation. |

---

## 6. Limitations and Assumptions

* **Approved Assumptions vs. Modeling Choices:** The 4-hostel / 120-room / 260-bed baseline, 4 user roles, and external SIS/FMS boundaries are approved Phase 1 assumptions. Service decompositions in the Sequence Diagram (`Authentication Service`, `Accommodation Request Service`, `Room Availability & Allocation Service`, `Notification Service`) and integration interface names (`SISIntegration`, `FeeManagementIntegration`) are logical design choices introduced for UML modeling clarity.
* **Mermaid Notation Limitations:** Mermaid does not provide native `usecaseDiagram` or `activityDiagram` syntax; therefore, `flowchart LR` (with boundary subgraph, stadium nodes, and stereotyped dashed dependencies) and `flowchart TD` (with swimlane subgraphs, decision diamonds, and start/end circles) were used so all diagrams remain plain-text, editable, and renderable in Markdown viewers.

---

## 7. Phase Completion Checklist

- [x] Use Case Diagram created and inspected (`Use_Case_Diagram.md`).
- [x] Class Diagram created and inspected (`Class_Diagram.md`).
- [x] Room Allocation Activity Diagram created and inspected (`Room_Allocation_Activity_Diagram.md`).
- [x] Room Allocation Sequence Diagram created and inspected (`Room_Allocation_Sequence_Diagram.md`).
- [x] System Design Review completed (`System_Design_Review.md`).
- [x] Root `README.md` updated with Phase 3 index.
- [x] Phase 1 and Phase 2 documents verified untouched.
