# UML Sequence Diagram: Room Allocation

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 3 – System Design and UML  

---

## 1. Purpose

This document presents the UML Sequence Diagram for the **Room Allocation** workflow in SmartHostel (`FR-01`, `FR-02`, `FR-05`, `FR-06`, `FR-07`, `FR-08`, `FR-09`, `NFR-05`, `NFR-08`). It details the chronological message flow between actors, internal SmartHostel services, and the external University SIS and Fee Management System, including all required alternative (`alt`) paths.

---

## 2. Room Allocation Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant UI as SmartHostel UI
    participant Auth as Authentication Service
    participant ReqSvc as Accommodation Request Service
    participant SISInt as SIS Integration
    participant SIS as University SIS (External)
    participant AllocSvc as Room Availability & Allocation Service
    participant FeeInt as Fee Management Integration
    participant FMS as University Fee Management System (External)
    actor Warden
    participant Notif as Notification Service

    %% Step 1-2: Login & Authentication
    Student->>+UI: Enter credentials & log in
    UI->>+Auth: authenticate(credentials)
    Auth-->>-UI: Session token & Student role verified
    UI-->>-Student: Display Student Dashboard

    %% Step 3-4: Request Submission & SIS Verification
    Student->>UI: Submit accommodation request (hostel, roomType)
    UI->>ReqSvc: submitRequest(studentId, hostel, roomType)
    ReqSvc->>+SISInt: verifyStudentEligibility(studentId)
    SISInt->>+SIS: fetchEnrollmentStatus(studentId)
    SIS-->>-SISInt: Return studentId & enrollmentStatus
    SISInt-->>-ReqSvc: Eligibility result

    alt Alternative 1: Inactive or ineligible student
        ReqSvc-->>UI: Block request (Inactive SIS status)
        UI-->>Student: Display eligibility error
    else Student is active and eligible
        %% Step 5: Check existing active allocation
        ReqSvc->>+AllocSvc: hasActiveAllocation(studentId)
        AllocSvc-->>-ReqSvc: Active allocation status

        alt Alternative 2: Existing active allocation found
            ReqSvc-->>UI: Block request (Duplicate active allocation)
            UI-->>Student: Display existing allocation error
        else No active allocation
            %% Step 6: Check room availability & capacity
            ReqSvc->>+AllocSvc: checkRoomAvailability(hostel, roomType)
            AllocSvc-->>-ReqSvc: Available rooms list

            alt Alternative 3: No suitable room available
                ReqSvc-->>UI: No vacant capacity for requested roomType
                UI-->>Student: Inform student no suitable room is available
            else Suitable room available
                %% Step 7-8: Retrieve & validate fee status
                ReqSvc->>+FeeInt: getValidatedFeeStatus(studentId)
                FeeInt->>+FMS: fetchFeeStatus(studentId)
                FMS-->>-FeeInt: Fee record or error/timeout

                alt Alternative 4: Missing, malformed, mismatched, or unavailable fee record
                    FeeInt-->>ReqSvc: FeeStatus = Unverified/Unavailable (never Paid)
                else Valid Student ID & recognized status (Paid / Pending / Overdue)
                    FeeInt-->>ReqSvc: Validated FeeStatus & paymentReference
                end
                deactivate FeeInt

                %% Step 9: Record Pending request & route to Warden
                ReqSvc->>ReqSvc: Save request (status = Pending)
                ReqSvc->>+Notif: notifyWarden(requestId, hostel)
                Notif-->>-Warden: Pending request alert
                ReqSvc-->>UI: Request recorded as Pending
                UI-->>Student: Confirm request submitted (Pending)

                %% Step 10-11: Warden review & decision
                Warden->>UI: Open pending request & view eligibility, availability, and fee status
                UI->>+ReqSvc: getRequestDetails(requestId)
                ReqSvc-->>-UI: Request, room availability & FeeStatus (verified or unverified)

                alt Alternative 5: Warden rejects request
                    Warden->>UI: rejectRequest(requestId, rejectionReason)
                    UI->>+ReqSvc: recordRejection(requestId, rejectionReason)
                    ReqSvc->>ReqSvc: Update status = Rejected
                    ReqSvc->>+Notif: notifyStudent(studentId, Rejected, rejectionReason)
                    Notif-->>-Student: Rejection notification
                    ReqSvc-->>-UI: Rejection recorded
                else Warden approves request
                    Warden->>UI: approveRequest(requestId, roomId)
                    UI->>+AllocSvc: finalizeAllocation(requestId, studentId, roomId)

                    %% Step 13: Final duplicate & capacity validation
                    AllocSvc->>AllocSvc: Re-validate no active allocation & room availableBeds > 0

                    alt Alternative 6: Final allocation validation failure
                        AllocSvc-->>UI: Block allocation (duplicate or capacity conflict)
                        UI-->>Warden: Display allocation conflict error (occupancy unchanged)
                    else Alternative 7: Successful allocation
                        AllocSvc->>AllocSvc: Create active RoomAllocation
                        AllocSvc->>AllocSvc: Increment occupiedBeds & decrement availableBeds
                        AllocSvc->>+ReqSvc: updateRequestStatus(requestId, Approved)
                        ReqSvc-->>-AllocSvc: Request marked Approved
                        AllocSvc->>+Notif: notifyStudent(studentId, Approved, roomId)
                        Notif-->>-Student: Allocation confirmation
                        AllocSvc-->>UI: Allocation confirmed
                        UI-->>Warden: Display updated occupancy & confirmation
                    end
                    deactivate AllocSvc
                end
            end
        end
    end
```

---

## 3. Sequence Explanation

1. **Authentication & Eligibility (`FR-01`, `FR-02`, `FR-05`):** The Student authenticates via `Authentication Service`, then submits an accommodation request. `Accommodation Request Service` queries `University SIS` (read-only) through `SIS Integration` and blocks inactive students (Alternative 1).
2. **Pre-Screening (`FR-07`, `FR-08`):** `Room Availability & Allocation Service` verifies the student has no active allocation (Alternative 2) and checks whether a room of the requested type has vacant beds (Alternative 3).
3. **Fee Validation Boundary (`FR-09`, `NFR-08`):** `Fee Management Integration` queries `University Fee Management System` (read-only) and validates that the returned `Student ID` matches and the status is `Paid`, `Pending`, or `Overdue`. Any missing, malformed, mismatched, or unavailable response is marked *Unverified/Unavailable* and is **never** treated as `Paid` (Alternative 4).
4. **Warden Decision & Atomic Finalization (`FR-06`, `FR-07`, `FR-08`, `NFR-05`):** The request is saved as `Pending` and routed to the `Warden`. If rejected (Alternative 5), the reason is stored and the student is notified. If approved, `Room Availability & Allocation Service` performs a final atomic check for duplicate allocations and room capacity: if a conflict occurs (Alternative 6), occupancy is untouched; if validation passes (Alternative 7), the allocation is created, bed counts are updated, the request is marked `Approved`, and the student receives confirmation.
