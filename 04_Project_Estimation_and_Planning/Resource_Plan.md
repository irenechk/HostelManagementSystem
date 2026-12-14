# Resource Plan: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  

---

## 1. Purpose

This document defines the human and non-human resources required to deliver **SmartHostel** across its **160-working-day** schedule, calculating total person-days and average staffing transparently and reconciling them directly with the Basic COCOMO effort estimate (**30.80 person-months**).

> **Role Clarification:** The **8 specialist role categories** below (with **nine project team members across eight role categories**, including **2 Backend Developers**) are **project delivery team roles**. They are distinct from the **4 SmartHostel system user roles** (Student, Warden, Administrator, Maintenance Staff). Likewise, role categories (8), project team members (9), and time-weighted average FTE (**4.16 FTE**) are distinct measures.

---

## 2. Human Resource Roles

| Project Role | Responsibilities | Required Skills | Active Activities |
| :--- | :--- | :--- | :--- |
| **Project Manager** | Oversee scope, schedule, COCOMO/CPM tracking, risk monitoring, and closure. | Project planning, estimation, risk management | `A`–`N` |
| **Business Analyst** | Elicit requirements, author SRS and RTM, coordinate SIS/FMS rules, support UAT. | Requirements engineering, business analysis | `A`–`D`, `K`, `M`–`N` |
| **System Designer** | Design UML Use Case, Class, Activity, and Sequence diagrams and guide architecture. | UML modeling, architecture, relational design | `A`–`F` |
| **Database Developer** | Design schema, foreign keys, and transactional constraints preventing duplicate allocations and capacity overruns. | Relational DB design, SQL, concurrency/locking | `C`, `E`–`H` |
| **Backend Developer (×2)** | Build auth, 4-role RBAC, SIS/FMS connectors, parallel `G` & `H` modules, and defect fixes. | Server-side web development, API integration, security | `C`, `E`–`N` |
| **Frontend Developer** | Implement role-based web dashboards for Students, Wardens, Administrators, and Maintenance Staff. | HTML/CSS/JS, responsive UI, form validation | `G`–`L` |
| **QA / Test Engineer** | Author test plans early; execute functional, concurrency, RBAC, load, and SIS/FMS failure tests; manage UAT. | Test planning, concurrency/security testing | `B`, `D`–`N` |
| **DevOps Engineer** | Plan infrastructure, configure CI/CD, staging/production environments, daily backups (RPO 24h / RTO 4h), and deploy. | CI/CD automation, server administration, backup/recovery | `D`, `I`–`N` |

---

## 3. Time-Phased Resource Allocation Table (160 Working Days)

| Schedule Period | Activities | Duration (Days) | Role & FTE Breakdown | Contributors Active | Total Period FTE | Person-Days (`Days × FTE`) |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: |
| **Days 1–8** | `A` | 8 | PM (1.0), BA (1.0), System Designer (0.5) | 3 | 2.5 | 20.0 |
| **Days 9–23** | `B` | 15 | PM (0.5), BA (1.0), System Designer (1.0), QA (0.5) | 4 | 3.0 | 45.0 |
| **Days 24–38** | `C` | 15 | PM (0.5), BA (0.5), System Designer (1.0), DB Dev (1.0), Backend Dev (0.5) | 5 | 3.5 | 52.5 |
| **Days 39–48** | `D` | 10 | PM (1.0), BA (0.5), System Designer (0.5), QA (0.5), DevOps (0.5) | 5 | 3.0 | 30.0 |
| **Days 49–83** | `E`, `F` | 35 | PM (0.5), DB Dev (1.0), Backend Dev ×2 (2.0), System Designer (0.5), QA (0.5) | 6 | 4.5 | 157.5 |
| **Days 84–107** | `G`, `H` | 24 | PM (0.5), Backend Dev ×2 (2.0), DB Dev (0.5), Frontend Dev (1.0), QA (1.0) | 6 | 5.0 | 120.0 |
| **Days 108–125** | `I` | 18 | PM (0.5), Frontend Dev (1.0), Backend Dev ×2 (1.5), QA (1.0), DevOps (0.5) | 6 | 4.5 | 81.0 |
| **Days 126–150** | `J`, `K`, `L` | 25 | PM (0.5), QA (1.0), BA (0.5), Backend Dev ×2 (1.5), Frontend Dev (1.0), DevOps (0.5) | 7 | 5.0 | 125.0 |
| **Days 151–160** | `M`, `N` | 10 | PM (1.0), DevOps (1.0), BA (0.5), QA (0.5), Backend Dev (0.5) | 5 | 3.5 | 35.0 |
| **Total** | **`A`–`N`** | **160** | **Nine project team members across eight role categories** | **Max 7 concurrent** | — | **666.0 person-days** |

---

## 4. Average Staffing & COCOMO Reconciliation

Using the standard formulas with **21.67 working days per person-month**:

$$\text{Total Planned Effort (Person-Months)} = \frac{666.0\text{ person-days}}{21.67\text{ days/month}} = \mathbf{30.73\text{ person-months}}$$

$$\text{Average Planned Staffing} = \frac{666.0\text{ person-days}}{160\text{ working days}} = \mathbf{4.16\text{ FTE}}$$

### Reconciliation Summary

| Metric | Basic COCOMO Model | Practical Resource Plan | Difference & Explanation |
| :--- | :---: | :---: | :--- |
| **Total Effort** | **30.80 person-months** | **30.73 person-months** (**666.0 person-days**) | **−0.07 PM (~0.2%)** — Reconciled within 0.5-FTE rounding granularity. |
| **Duration** | **8.30 months** (~180 working days) | **~7.38 months** (**160 working days**) | **−0.92 months (~11%)** — Parallel modules (`G` \|\| `H`) and parallel QA/DevOps (`J` \|\| `L`) compress calendar time, not total effort. |
| **Average Staffing** | **3.71 FTE** | **4.16 FTE** | **+0.45 FTE** — Delivering ~30.8 PM of effort in 160 days instead of ~180 days requires slightly higher average FTE (peaking at 5.0 FTE out of 9 project team members). |

---

## 5. Non-Human Resources

*(Note: All items below represent planned project infrastructure; no commercial licenses are claimed to be pre-purchased.)*

| Resource Category | Planned Requirement | Purpose |
| :--- | :--- | :--- |
| **Development Computers** | Standard student/developer laptops or lab workstations | Local coding, UML modeling, and documentation |
| **Software Development Tools** | Standard IDE/code editor, runtime environment, and browser dev tools | Writing and debugging frontend and backend code |
| **Version Control** | Git repository hosting | Source code versioning, branching, and review |
| **Database Environment** | Relational DBMS supporting ACID transactions and row-level locking | Enforcing unique active allocation and capacity constraints |
| **Testing Environment** | Dedicated staging server + mock SIS/FMS test stubs | Executing concurrency, RBAC, and failure-handling tests |
| **Hosting / Deployment Environment** | University internal web/application server + automated backup storage | Hosting SmartHostel and supporting daily backups (`NFR-07`) |
| **Documentation Tools** | Markdown editors with Mermaid diagram support | Maintaining SRS, UML, planning, and closure records |

---

## 6. Resource Allocation & Conflict Management

1. **Parallel Execution:** Assigning **2 Backend Developers** during Days 84–107 allows Activity `G` (24 days) and Activity `H` (16 days) to execute concurrently. Similarly, DevOps (`L`, 8 days) runs in parallel with QA (`J` + `K`, 25 days).
2. **Potential Resource Conflicts:** Peak staffing reaches **5.0 FTE** (7 of 9 team members active) during `G`/`H` and `J`/`K`/`L`, remaining comfortably within the 9-member team pool.
3. **Reallocation Strategy:** Because Activity `H` has **8 days of float** and Activity `L` has **17 days of float**, the second Backend Developer can assist with critical-path module `G` or early UI integration (`I`) if `G` experiences delays, protecting Day 160 completion.
