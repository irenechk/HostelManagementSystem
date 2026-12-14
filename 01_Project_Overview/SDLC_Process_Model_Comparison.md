# SDLC Process Model Comparison: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 1 – Project Overview  

---

## 1. Introduction to Software Development Life Cycle (SDLC)

The **Software Development Life Cycle (SDLC)** is a structured sequence of stages used to plan, design, build, test, deploy, and maintain a software system. Selecting an appropriate SDLC model helps a project team manage requirements, schedule, risks, and quality effectively.

For **SmartHostel**, Case Study No. 167 requires comparing three classic process models—**Waterfall**, **Agile**, and **Incremental**—and recommending the best fit for a university hostel management system with 4 hostels (120 rooms, 260 beds), 4 user roles, 12 functional requirements, 8 non-functional requirements, and external integrations with the University Student Information System (SIS) and Fee Management System (FMS).

---

## 2. Waterfall Model

### Explanation
The **Waterfall Model** is a linear, sequential process where each phase—requirements, system design, implementation, testing, deployment, and maintenance—must be completed and approved before the next phase begins.

### Advantages
* Clear phase boundaries, milestones, and comprehensive upfront documentation (such as the SRS, UML diagrams, and WBS).
* Easy to track progress and manage within a fixed academic or university schedule.
* Well-suited when core requirements (such as preventing duplicate allocations and enforcing room capacities) are known early.

### Disadvantages
* Difficult and costly to accommodate requirement changes once implementation has started.
* Working software is delivered only near the end of the project, delaying user feedback from Students, Wardens, Administrators, and Maintenance Staff.
* External integration issues (such as SIS or FMS payload mismatches) may be discovered late if testing is deferred until after full coding.

---

## 3. Agile Model

### Explanation
The **Agile Model** develops software in short, iterative cycles (sprints) with continuous collaboration between developers and stakeholders, delivering small working increments frequently and adapting quickly to changing requirements.

### Advantages
* High flexibility to refine user interfaces and workflows (such as Warden dashboards or complaint views) based on early stakeholder feedback.
* Frequent testing and integration reduce the risk of late surprises.
* Encourages close communication among team members and university staff.

### Disadvantages
* Less emphasis on heavy upfront documentation, which can conflict with academic case-study deliverables requiring a formal SRS, UML package, and COCOMO baseline up front.
* Requires continuous availability of university stakeholders (Wardens, Administrators, SIS/FMS contacts) throughout every sprint.
* Scope can expand easily if strict change control is not maintained.

---

## 4. Incremental Model

### Explanation
The **Incremental Model** combines structured upfront planning and requirements analysis with phased delivery in functional increments. After establishing the complete system requirements and architecture, the software is built and tested module by module—each increment adding usable capability until the full system is delivered.

### Advantages
* Preserves clear upfront documentation (SRS, UML diagrams, COCOMO, WBS, and Risk Register) before coding begins.
* Delivers core modules early—for example, Increment 1 (Authentication, RBAC, Hostel/Room setup, SIS integration) followed by Increment 2 (Room Allocation, Occupancy, Fee status) and Increment 3 (Visitor tracking, Complaints, Reporting).
* Allows early testing of high-risk areas such as duplicate-allocation concurrency and SIS/FMS integration before the entire system is finished.
* Easier to manage schedule and resource parallelization (such as parallel Backend Developers for Allocation and Visitor/Complaint modules).

### Disadvantages
* Requires careful upfront architectural design so later increments integrate cleanly with earlier ones.
* Needs clear interface definitions between modules from the start.
* More planning effort than pure ad-hoc development.

---

## 5. Comparison Table

| Criterion | Waterfall Model | Agile Model | Incremental Model |
| :--- | :--- | :--- | :--- |
| **Structure** | Strictly linear and sequential | Iterative sprints with evolving scope | Upfront baseline + phased module increments |
| **Documentation** | Heavy and formal upfront | Lightweight, evolving | Structured upfront SRS/UML + modular delivery |
| **Requirement Flexibility** | Low once phase is signed off | Very high | Moderate (controlled between increments) |
| **Working Software Delivery** | End of project | Every short sprint (1–4 weeks) | After each functional increment |
| **Risk Detection** | Late (testing happens after full build) | Early and continuous | Early for core/high-risk modules |
| **Fit with Case Study No. 167** | Fits documentation deliverables, but delays integration testing | Good for UI feedback, weak on formal upfront SRS/COCOMO | Strong fit: supports full SRS/UML + staged module build & testing |

---

## 6. Recommended SDLC Model for SmartHostel

**Recommended Model:** **Incremental Model**

---

## 7. Justification for the Recommendation

The **Incremental Model** is the most suitable process model for SmartHostel for five practical reasons:

1. **Supports Formal Upfront Deliverables:** Case Study No. 167 requires a complete SRS (12 FRs, 8 NFRs), 4 UML diagrams, COCOMO estimation, WBS, Gantt chart, and Risk Register before implementation. The Incremental Model establishes this baseline cleanly before coding starts.
2. **Addresses High-Risk Requirements Early:** SmartHostel's most critical technical risks—duplicate active room allocations (`R-01`), room capacity overruns (`R-02`), and SIS/FMS integration (`R-04`, `R-05`)—can be built and tested in the earliest increments rather than waiting until the end of the project.
3. **Matches the Project Schedule and Parallel Work:** In the 160-working-day schedule, core backend/auth/integrations (`E`, `F`) are built first, followed by parallel development of Allocation/Fee (`G`) and Visitor/Complaint (`H`) increments, then UI integration (`I`) and testing (`J`, `K`). This maps directly to incremental delivery.
4. **Allows Controlled User Feedback:** Wardens and Administrators can review core room-allocation workflows in an early increment without destabilizing the entire project scope.
5. **Handles Future Changes Safely:** If the university later confirms new fee-blocking rules or additional reports, they can be scheduled into a subsequent increment without rewriting the foundational architecture.
