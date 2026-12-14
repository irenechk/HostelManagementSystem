# UML Use Case Diagram: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 3 – System Design and UML  

---

## 1. Purpose

This document presents the UML Use Case Diagram for **SmartHostel**, illustrating the system boundary, the four primary internal actors (**Student**, **Warden**, **Administrator**, **Maintenance Staff**), the two external university systems (**University SIS**, **University Fee Management System**), and the core use cases required by Case Study No. 167 and the approved SRS (`FR-01` to `FR-12`).

> **Notation Note:** Mermaid does not provide a native `usecaseDiagram` syntax. To keep the diagram editable and renderable in standard Markdown viewers, this diagram uses a Mermaid `flowchart LR` with UML-style conventions: a labeled `subgraph` for the SmartHostel system boundary, stadium-shaped nodes `([...])` for use cases, solid lines for actor associations, and dashed stereotyped arrows (`<<include>>`, `<<extend>>`) for use-case relationships.

---

## 2. Use Case Diagram

```mermaid
flowchart LR
    %% Primary Internal Actors
    Student["Actor: Student"]
    Warden["Actor: Warden"]
    Admin["Actor: Administrator"]
    Maint["Actor: Maintenance Staff"]

    %% External Systems
    SIS["External System: University SIS"]
    FMS["External System: University Fee Management System"]

    subgraph SmartHostel ["System Boundary: SmartHostel"]
        direction TB

        %% Authentication
        UC_Login(["Log In"])

        %% Student & Request Use Cases
        UC_ViewProf(["View Personal Hostel Info"])
        UC_ViewAvail(["View Room Availability"])
        UC_SubReq(["Submit Accommodation Request"])
        UC_ViewReqStat(["View Accommodation Request Status"])
        UC_ViewAlloc(["View Own Room Allocation"])
        UC_ViewOwnFee(["View Own Hostel Fee Status"])
        UC_RegVis(["Register Visitor"])
        UC_RecVis(["Record Visitor Entry/Exit Info"])
        UC_SubComp(["Submit Maintenance Complaint"])
        UC_TrackComp(["Track Complaint Status"])

        %% Warden Use Cases
        UC_ViewPend(["View Pending Accommodation Requests"])
        UC_VerElig(["Verify Student Eligibility"])
        UC_ViewVerFee(["View Latest Verified Fee Status"])
        UC_ChkAvail(["Check Room Availability"])
        UC_ApprReq(["Approve Accommodation Request"])
        UC_RejReq(["Reject Accommodation Request with Reason"])
        UC_ValDupCap(["Validate Duplicate Allocation & Room Capacity"])
        UC_MonOcc(["Monitor Hostel Occupancy"])
        UC_MonVis(["Monitor Visitor Records"])
        UC_RevComp(["Review Complaints"])
        UC_AssignComp(["Assign Complaints to Maintenance Staff"])

        %% Administrator Use Cases
        UC_MgmtStud(["Manage Student Hostel Records"])
        UC_MgmtHostel(["Manage Hostel Records"])
        UC_MgmtRoom(["Manage Room Records"])
        UC_MgmtUser(["Manage User Accounts"])
        UC_MgmtRole(["Manage Role Permissions"])
        UC_RepOcc(["View Hostel Occupancy Reports"])
        UC_RepFee(["View Fee Status Summaries"])
        UC_RepVis(["View Visitor Reports"])
        UC_RepComp(["View Complaint Reports"])

        %% Maintenance Staff Use Cases
        UC_ViewAssign(["View Assigned Complaints"])
        UC_UpdProg(["Update Complaint Progress"])
        UC_RecRes(["Record Resolution Details"])
        UC_MarkRes(["Mark Assigned Complaint as Resolved"])

        %% Shared Validation
        UC_ValFee(["Validate Returned Fee Records"])

        %% Include / Extend Relationships
        UC_SubReq -.->|"<<include>>"| UC_VerElig
        UC_ApprReq -.->|"<<include>>"| UC_VerElig
        UC_ApprReq -.->|"<<include>>"| UC_ViewVerFee
        UC_ApprReq -.->|"<<include>>"| UC_ChkAvail
        UC_ApprReq -.->|"<<include>>"| UC_ValDupCap
        UC_RejReq -.->|"<<extend>>"| UC_ViewPend
        UC_ViewVerFee -.->|"<<include>>"| UC_ValFee
        UC_ViewOwnFee -.->|"<<include>>"| UC_ValFee
        UC_RepFee -.->|"<<include>>"| UC_ValFee
        UC_MarkRes -.->|"<<include>>"| UC_RecRes
    end

    %% Student Associations
    Student --- UC_Login
    Student --- UC_ViewProf
    Student --- UC_ViewAvail
    Student --- UC_SubReq
    Student --- UC_ViewReqStat
    Student --- UC_ViewAlloc
    Student --- UC_ViewOwnFee
    Student --- UC_RegVis
    Student --- UC_RecVis
    Student --- UC_SubComp
    Student --- UC_TrackComp

    %% Warden Associations
    Warden --- UC_Login
    Warden --- UC_ViewPend
    Warden --- UC_VerElig
    Warden --- UC_ViewVerFee
    Warden --- UC_ChkAvail
    Warden --- UC_ApprReq
    Warden --- UC_RejReq
    Warden --- UC_MonOcc
    Warden --- UC_MonVis
    Warden --- UC_RevComp
    Warden --- UC_AssignComp

    %% Administrator Associations
    Admin --- UC_Login
    Admin --- UC_MgmtStud
    Admin --- UC_MgmtHostel
    Admin --- UC_MgmtRoom
    Admin --- UC_MgmtUser
    Admin --- UC_MgmtRole
    Admin --- UC_RepOcc
    Admin --- UC_RepFee
    Admin --- UC_RepVis
    Admin --- UC_RepComp

    %% Maintenance Staff Associations
    Maint --- UC_Login
    Maint --- UC_ViewAssign
    Maint --- UC_UpdProg
    Maint --- UC_RecRes
    Maint --- UC_MarkRes

    %% External System Interactions
    UC_VerElig --- SIS
    UC_MgmtStud --- SIS
    UC_ValFee --- FMS
```

---

## 3. Actor and External System Summary

| Actor / System | Type | Key Interactions in SmartHostel |
| :--- | :--- | :--- |
| **Student** | Primary Internal Actor | Authenticates, views availability/own allocation/fee status, submits accommodation requests, registers visitors, and submits/tracks complaints. |
| **Warden** | Primary Internal Actor | Authenticates, reviews pending requests, verifies eligibility and latest fee status, approves/rejects allocations, monitors occupancy/visitors, and assigns complaints. |
| **Administrator** | Primary Internal Actor | Authenticates, manages student/hostel/room/user/role records, and views consolidated occupancy, fee, visitor, and complaint reports. |
| **Maintenance Staff** | Primary Internal Actor | Authenticates, views assigned complaints, updates repair progress, records resolution details, and marks complaints resolved. |
| **University SIS** | External System | Provides authoritative student identity and active enrollment verification (`FR-02`, `FR-05`). |
| **University Fee Management System** | External System | Provides hostel fee status records (`Paid`, `Pending`, `Overdue`) for validation and display (`FR-09`); does not receive payment-processing requests from SmartHostel. |
