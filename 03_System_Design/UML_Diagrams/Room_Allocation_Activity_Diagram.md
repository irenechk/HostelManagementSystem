# UML Activity Diagram: Room Allocation

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 3 – System Design and UML  

---

## 1. Purpose

This document presents the UML Activity Diagram for the **Room Allocation** workflow in SmartHostel (`FR-01`, `FR-02`, `FR-05`, `FR-06`, `FR-07`, `FR-08`, `FR-09`, `NFR-05`, `NFR-08`), showing responsibilities across the **Student**, **SmartHostel System**, **External Systems (SIS & Fee Management System)**, and **Warden**.

> **Notation Note:** Mermaid does not have a dedicated `activityDiagram` keyword. This diagram uses a Mermaid `flowchart TD` structured with UML activity conventions: `subgraph` swimlanes for actors/systems, rounded rectangles for actions, diamonds `{...}` for decision nodes with explicit `Yes`/`No` branches, and circle nodes for initial (`Start`) and final (`End`) states.

---

## 2. Room Allocation Activity Diagram

```mermaid
flowchart TD
    subgraph Lane_Student ["Swimlane: Student"]
        Start(("Start"))
        S_Login["Log into SmartHostel"]
        S_SubReq["Submit Accommodation Request (Hostel & Room Type)"]
        S_NotifyFail["Receive Block / Rejection / Unavailability Notice"]
        S_Confirm["Receive Confirmation & View Allocation Details"]
        EndNode(("End"))
    end

    subgraph Lane_System ["Swimlane: SmartHostel System"]
        Sys_Auth["Authenticate User & Verify Student Role"]
        Sys_ReqSIS["Request Student Eligibility Check"]
        Dec_Active{"Is Student Active & Eligible?"}
        Sys_BlockInact["Block Request & Record Reason"]
        Sys_ChkDup["Check Existing Active Allocation"]
        Dec_HasAlloc{"Already Has Active Allocation?"}
        Sys_BlockDup["Block Request & Display Reason"]
        Sys_ChkRoom["Check Room Availability & Capacity"]
        Dec_RoomAvail{"Suitable Room Available?"}
        Sys_NoRoom["Inform Student: No Suitable Room Available"]
        Sys_ReqFee["Retrieve & Validate Latest Fee Status"]
        Dec_FeeVer{"Is Fee Information Verified?"}
        Sys_FeeUnver["Mark Fee Status Unavailable/Unverified (Never Paid)"]
        Sys_FeeVer["Display Verified Fee Status (Paid / Pending / Overdue)"]
        Sys_Route["Record Pending Request & Route to Warden"]
        Sys_RecRej["Record Rejection Reason & Update Status: Rejected"]
        Sys_FinalVal["Perform Final Duplicate-Allocation & Capacity Validation"]
        Dec_FinalOK{"All Validations Still Successful?"}
        Sys_BlockFinal["Block Allocation & Inform Warden"]
        Sys_CreateAlloc["Create Active Room Allocation"]
        Sys_UpdOcc["Update Occupied & Available Bed Counts"]
        Sys_UpdReq["Update Request Status to Approved"]
    end

    subgraph Lane_External ["Swimlane: External Systems (SIS & FMS)"]
        Ext_SIS["University SIS: Verify Active Enrollment"]
        Ext_FMS["University FMS: Return Hostel Fee Status Record"]
    end

    subgraph Lane_Warden ["Swimlane: Warden"]
        W_Review["Review Eligibility, Room Availability & Fee Status"]
        Dec_Warden{"Approve Request?"}
        W_Notified["Receive Validation Failure Notice"]
    end

    %% Flow Sequence
    Start --> S_Login
    S_Login --> Sys_Auth
    Sys_Auth --> S_SubReq
    S_SubReq --> Sys_ReqSIS
    Sys_ReqSIS --> Ext_SIS
    Ext_SIS --> Dec_Active

    Dec_Active -->|No| Sys_BlockInact
    Sys_BlockInact --> S_NotifyFail
    S_NotifyFail --> EndNode

    Dec_Active -->|Yes| Sys_ChkDup
    Sys_ChkDup --> Dec_HasAlloc

    Dec_HasAlloc -->|Yes| Sys_BlockDup
    Sys_BlockDup --> S_NotifyFail

    Dec_HasAlloc -->|No| Sys_ChkRoom
    Sys_ChkRoom --> Dec_RoomAvail

    Dec_RoomAvail -->|No| Sys_NoRoom
    Sys_NoRoom --> S_NotifyFail

    Dec_RoomAvail -->|Yes| Sys_ReqFee
    Sys_ReqFee --> Ext_FMS
    Ext_FMS --> Dec_FeeVer

    Dec_FeeVer -->|No| Sys_FeeUnver
    Sys_FeeUnver --> Sys_Route
    Dec_FeeVer -->|Yes| Sys_FeeVer
    Sys_FeeVer --> Sys_Route

    Sys_Route --> W_Review
    W_Review --> Dec_Warden

    Dec_Warden -->|No| Sys_RecRej
    Sys_RecRej --> S_NotifyFail

    Dec_Warden -->|Yes| Sys_FinalVal
    Sys_FinalVal --> Dec_FinalOK

    Dec_FinalOK -->|No| Sys_BlockFinal
    Sys_BlockFinal --> W_Notified
    W_Notified --> EndNode

    Dec_FinalOK -->|Yes| Sys_CreateAlloc
    Sys_CreateAlloc --> Sys_UpdOcc
    Sys_UpdOcc --> Sys_UpdReq
    Sys_UpdReq --> S_Confirm
    S_Confirm --> EndNode
```

---

## 3. Workflow & Validation Summary

* **Early Eligibility & Duplicate Checks (`FR-02`, `FR-05`, `FR-07`):** Immediately after request submission, SmartHostel verifies active enrollment via the external SIS and ensures the student does not already hold an active allocation.
* **Fee Verification Without Hardcoded Rejection (`FR-09`, `FR-06`):** SmartHostel validates the fee record returned by the external Fee Management System. If the record is missing, malformed, mismatched, or unavailable, it is shown to the Warden as *unverified/unavailable* and is **never** treated as `Paid`. Furthermore, `Pending` or `Overdue` statuses are displayed to the Warden without auto-rejecting the student, leaving any blocking policy to university confirmation.
* **Mandatory Warden Approval & Final Concurrency Validation (`FR-06`, `FR-07`, `NFR-05`):** No `RoomAllocation` is created before Warden approval. Immediately upon approval, SmartHostel re-runs duplicate-allocation and room-capacity checks atomically before creating the allocation and updating bed counts.
