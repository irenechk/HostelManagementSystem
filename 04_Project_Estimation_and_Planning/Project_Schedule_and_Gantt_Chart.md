# Project Schedule and Gantt Chart: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  

---

## 1. Purpose

This document defines the **160-working-day (32-week, ~7.38-calendar-month)** project schedule and Gantt chart for **SmartHostel**, aligning directly with the 14 work packages in [Work_Breakdown_Structure.md](./Work_Breakdown_Structure.md) and the network calculations in [Critical_Path_Analysis.md](./Critical_Path_Analysis.md).

> **Schedule Baseline Assumption:** As a proposed academic planning assumption, **Day 1** is anchored to **Monday, 2027-01-04**, counting **5 working days per week** (Monday–Friday, excluding weekends). Using a Day 1–160 working-day scale aligns closely with the **8.30-month** Basic COCOMO duration while keeping Critical Path Method (CPM) calculations exact.

---

## 2. Project Schedule Table

| Activity ID | WBS ID | Task Name | Start Day | Duration (Working Days) | Finish Day | Predecessors | Responsible Role | Milestone |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| **A** | 1.1.1 | Project Initiation & Foundation | Day 1 | 8 | Day 8 | — | Project Manager / BA | **M1:** Foundation Approved |
| **B** | 1.2.1 | Requirements Engineering & SRS | Day 9 | 15 | Day 23 | A | Business Analyst | **M2:** SRS Baseline Signed Off |
| **C** | 1.3.1 | System Design & UML Diagrams | Day 24 | 15 | Day 38 | B | System Designer | **M3:** UML Design Approved |
| **D** | 1.4.1 | Project Estimation & Planning | Day 39 | 10 | Day 48 | C | Project Manager | **M4:** Planning Baseline Approved |
| **E** | 1.5.1 | Database Schema & Core Backend | Day 49 | 15 | Day 63 | D | Database / Backend Dev | — |
| **F** | 1.5.2 | Auth, RBAC & SIS/FMS Integrations | Day 64 | 20 | Day 83 | E | Backend Developer | — |
| **G** | 1.5.3 | Allocation, Occupancy & Fee Modules | Day 84 | 24 | Day 107 | F | Backend Developer | — |
| **H** | 1.5.4 | Visitor & Complaint Modules | Day 84 | 16 | Day 99 | F | Backend Developer | — |
| **I** | 1.5.5 | Frontend UI Integration (4 Roles) | Day 108 | 18 | Day 125 | G, H | Frontend Developer | **M5:** Feature-Complete Build |
| **J** | 1.6.1 | System, Concurrency & Integration QA | Day 126 | 15 | Day 140 | I | QA/Test Engineer | — |
| **K** | 1.6.2 | UAT & Defect Resolution | Day 141 | 10 | Day 150 | J | QA Engineer / Devs | **M6:** QA & UAT Sign-Off |
| **L** | 1.7.1 | CI/CD & Deployment Preparation | Day 126 | 8 | Day 133 | I | DevOps Engineer | — |
| **M** | 1.7.2 | Production Deployment & Rollout | Day 151 | 5 | Day 155 | K, L | DevOps Engineer | **M7:** Production Go-Live |
| **N** | 1.8.1 | Project Closure & Handover | Day 156 | 5 | Day 160 | M | Project Manager | **M8:** Final Project Closure |

---

## 3. Gantt Chart

```mermaid
gantt
    title SmartHostel Project Schedule (160 Working Days / 32 Weeks)
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    excludes weekends

    section 1. Initiation & Planning
    A - Project Initiation & Foundation       :a, 2027-01-04, 8d
    M1 Foundation Approved                    :milestone, m1, after a, 0d
    B - Requirements Engineering & SRS        :b, after a, 15d
    M2 SRS Baseline Signed Off                :milestone, m2, after b, 0d
    C - System Design & UML Diagrams          :c, after b, 15d
    M3 UML Design Approved                    :milestone, m3, after c, 0d
    D - Project Estimation & Planning         :d, after c, 10d
    M4 Planning Baseline Approved             :milestone, m4, after d, 0d

    section 2. Development & Implementation
    E - Database Schema & Core Backend        :e, after d, 15d
    F - Auth, RBAC & SIS/FMS Integrations     :f, after e, 20d
    G - Allocation, Occupancy & Fee Modules   :g, after f, 24d
    H - Visitor & Complaint Modules           :h, after f, 16d
    I - Frontend UI Integration (4 Roles)     :i, after g h, 18d
    M5 Feature-Complete Build                 :milestone, m5, after i, 0d

    section 3. Testing & QA
    J - System, Concurrency & Integration QA  :j, after i, 15d
    K - UAT & Defect Resolution               :k, after j, 10d
    M6 QA & UAT Sign-Off                      :milestone, m6, after k, 0d

    section 4. Deployment & Closure
    L - CI/CD & Deployment Preparation        :l, after i, 8d
    M - Production Deployment & Rollout       :m, after k l, 5d
    M7 Production Go-Live                     :milestone, m7, after m, 0d
    N - Project Closure & Handover            :n, after m, 5d
    M8 Final Project Closure                  :milestone, m8, after n, 0d
```

---

## 4. Schedule Explanation & Alignment with COCOMO

1. **Alignment with Basic COCOMO (`8.30 months` vs. `~7.38 months`):** Basic COCOMO estimates **8.30 months** (~180 working days) for unadjusted sequential-equivalent industrial delivery. Extending our schedule to **160 working days** (**32 weeks / ~7.38 calendar months**) keeps the plan realistic and within ~11% of the COCOMO baseline. The ~0.92-month difference is achieved by running two independent development modules in parallel (`G` and `H`, staffed by two Backend Developers) and running DevOps preparation (`L`) in parallel with QA (`J`).
2. **Sequential Foundation (`A` → `B` → `C` → `D`):** Initiation, Requirements, UML Design, and Estimation/Planning run sequentially so each phase is formally approved before implementation begins.
3. **Core Backend & Integration Foundation (`E` → `F`):** Database constraints (preventing duplicate active allocations and capacity overruns), RBAC, and SIS/FMS connectors are built first because all user-facing modules depend on them.
4. **Parallel Module Development (`G` || `H`) & Parallel QA/DevOps (`J` || `L`):** `H` (16 days) runs alongside `G` (24 days) with 8 days of float; `L` (8 days) runs alongside `J` + `K` (25 days) with 17 days of float.
5. **Milestones (`M1`–`M8`):** Eight formal checkpoints track progress from Foundation (`M1`, Day 8) to Final Closure (`M8`, Day 160).
