# UML Class Diagram: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 3 – System Design and UML  

---

## 1. Purpose

This document defines the UML Class Diagram for **SmartHostel**, capturing the core domain entities, user role hierarchy, attributes, operations, associations, multiplicities, and external integration boundaries required by Case Study No. 167 and the approved SRS (`FR-01` to `FR-12`).

---

## 2. Class Diagram

```mermaid
classDiagram
    direction TB

    class User {
        +String userId
        +String name
        +String email
        +String passwordHash
        +String role
        +String accountStatus
        +login()
    }

    class Student {
        +String studentId
        +String enrollmentStatus
        +viewAllocation()
        +submitAccommodationRequest()
        +submitComplaint()
    }

    class Warden {
        +String wardenId
        +String assignedHostel
        +reviewRequest()
        +approveRequest()
        +rejectRequest()
        +assignComplaint()
    }

    class Administrator {
        +String administratorId
        +manageHostel()
        +manageRoom()
        +manageUser()
        +generateReports()
    }

    class MaintenanceStaff {
        +String staffId
        +viewAssignedComplaints()
        +updateComplaintStatus()
        +recordResolution()
    }

    class Hostel {
        +String hostelId
        +String hostelName
        +String address
        +int totalRooms
        +int totalBeds
        +getOccupancy()
    }

    class Room {
        +String roomId
        +String roomNumber
        +String roomType
        +int bedCapacity
        +int occupiedBeds
        +int availableBeds
        +checkAvailability()
        +updateOccupancy()
    }

    class AccommodationRequest {
        +String requestId
        +Date requestDate
        +String preferredHostel
        +String preferredRoomType
        +String status
        +String rejectionReason
        +submit()
        +approve()
        +reject()
    }

    class RoomAllocation {
        +String allocationId
        +Date allocationDate
        +String allocationStatus
        +Date vacatingDate
        +activateAllocation()
        +closeAllocation()
    }

    class Visitor {
        +String visitorId
        +String visitorName
        +String contactOrIdReference
    }

    class VisitorEntry {
        +String visitorEntryId
        +DateTime entryTimestamp
        +DateTime exitTimestamp
        +registerEntry()
        +recordExit()
    }

    class Complaint {
        +String complaintId
        +String category
        +String description
        +DateTime submissionDate
        +String status
        +String resolutionDetails
        +updateStatus()
        +recordResolution()
    }

    class FeeStatus {
        +String feeRecordId
        +String studentId
        +String status
        +String paymentReference
        +DateTime lastVerifiedAt
        +validateRecord()
    }

    class SISIntegration {
        <<interface>>
        +fetchStudentEligibility(studentId)
        +syncStudentProfile(studentId)
    }

    class FeeManagementIntegration {
        <<interface>>
        +fetchFeeStatus(studentId)
        +validateFeeRecord(feeRecord)
    }

    class UniversitySIS {
        <<external>>
    }

    class UniversityFeeManagementSystem {
        <<external>>
    }

    %% Inheritance
    User <|-- Student
    User <|-- Warden
    User <|-- Administrator
    User <|-- MaintenanceStaff

    %% Hostel & Room Structure
    Hostel "1" *-- "1..*" Room : contains
    Warden "1" -- "1" Hostel : manages

    %% Accommodation Request & Allocation
    Student "1" -- "0..*" AccommodationRequest : submits
    Warden "1" -- "0..*" AccommodationRequest : reviews
    AccommodationRequest "0..1" -- "0..1" RoomAllocation : results in
    Student "1" -- "0..*" RoomAllocation : holds historical
    Room "1" -- "0..*" RoomAllocation : hosts

    %% Visitor Tracking
    Student "1" -- "0..*" VisitorEntry : receives
    Visitor "1" -- "0..*" VisitorEntry : logs

    %% Complaint Management
    Student "1" -- "0..*" Complaint : submits
    Warden "1" -- "0..*" Complaint : reviews and assigns
    MaintenanceStaff "0..1" -- "0..*" Complaint : resolves

    %% Fee Status & External Integrations
    Student "1" -- "0..*" FeeStatus : has verified
    Student ..> SISIntegration : verified via
    FeeStatus ..> FeeManagementIntegration : retrieved via
    SISIntegration ..> UniversitySIS : queries
    FeeManagementIntegration ..> UniversityFeeManagementSystem : queries

    note for RoomAllocation "Business Constraints:\n1. Max 1 Active RoomAllocation per Student.\n2. Active allocations per Room <= bedCapacity (1, 2, or 3).\n3. Created only after Warden approval."
    note for FeeStatus "Recognized statuses: Paid, Pending, Overdue.\nMissing/invalid data is flagged unverified (never Paid).\nFinancial ledger remains in external FMS."
```

---

## 3. Class Interaction & Constraint Summary

1. **User Hierarchy & Role-Based Access (`FR-01`, `NFR-01`, `NFR-02`):** `User` holds shared authentication attributes (`userId`, `passwordHash`, `role`, `accountStatus`) and `login()`, while `Student`, `Warden`, `Administrator`, and `MaintenanceStaff` specialize role-specific operations.
2. **Hostel & Room Baseline (`FR-03`, `FR-04`, `FR-08`):** Under the approved academic assumptions, `Hostel` represents the 4 hostels (`H1`–`H4`), each containing 30 `Room` instances (120 rooms total, 260 beds). `Room.bedCapacity` is 1 (Single), 2 (Double), or 3 (Triple), and `occupiedBeds` / `availableBeds` are updated atomically on allocation or vacating.
3. **Allocation & Duplicate Prevention (`FR-05`, `FR-06`, `FR-07`, `NFR-05`):** A `Student` may submit multiple historical `AccommodationRequest` records, but an explicit business constraint enforces **at most one `RoomAllocation` with `allocationStatus = Active` per `Student`** and ensures active allocations for a `Room` never exceed `bedCapacity`. Every `RoomAllocation` is created only upon `Warden` approval.
4. **Visitor & Complaint Lifecycles (`FR-10`, `FR-11`, `FR-12`):** `VisitorEntry` links a `Visitor` to a resident `Student` with entry and exit timestamps. `Complaint` tracks the approved lifecycle (`Submitted` → `Reviewed by Warden` → `Assigned` → `In Progress` → `Resolved`) across `Student`, `Warden`, and `MaintenanceStaff`.
5. **External System Separation (`FR-02`, `FR-09`, `NFR-08`):** `SISIntegration` and `FeeManagementIntegration` isolate SmartHostel from `UniversitySIS` and `UniversityFeeManagementSystem`. `FeeStatus.validateRecord()` verifies `studentId` and ensures `status` is one of `Paid`, `Pending`, or `Overdue`, flagging missing or invalid responses as unverified rather than `Paid`.
