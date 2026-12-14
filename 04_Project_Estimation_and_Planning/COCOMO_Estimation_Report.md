# COCOMO Estimation Report: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  

---

## 1. Purpose

This report estimates the software development effort, duration, and average staffing for **SmartHostel** using the **Basic Constructive Cost Model (COCOMO)**, based on the approved Phase 1–3 scope, requirements (`FR-01`–`FR-12`, `NFR-01`–`NFR-08`), and UML design.

> **Important Planning Notice:** SmartHostel is currently in the design and planning stage; no application source code exists yet. Therefore, the software size in KLOC below is a **proposed academic planning assumption** derived from the approved modules, not a measurement of implemented code.

---

## 2. COCOMO Mode Selection

Basic COCOMO defines three development modes:

| Mode | Typical Characteristics | Coefficients ($a, b, c, d$) |
| :--- | :--- | :--- |
| **Organic** | Small, simple, standalone software built by a small experienced team with minimal external constraints. | $a=2.4, b=1.05, c=2.5, d=0.38$ |
| **Semi-Detached** | Medium-complexity project with a mix of standard and non-trivial requirements, external interfaces, and moderate constraints. | $a=3.0, b=1.12, c=2.5, d=0.35$ |
| **Embedded** | Complex real-time or hardware-coupled systems with tight, inflexible operational constraints. | $a=3.6, b=1.20, c=2.5, d=0.32$ |

### Selected Mode: **Semi-Detached**

**Justification:**
1. SmartHostel is a medium-sized university web system (4 hostels, 120 rooms, 260 beds) rather than a trivial standalone application.
2. While core CRUD operations are straightforward, the system must integrate with **two external university systems** (University SIS and University Fee Management System) under strict data-validation rules (`FR-02`, `FR-09`, `NFR-08`).
3. The system enforces **strict 4-role RBAC** (`NFR-02`) and **concurrent transaction integrity** (`FR-07`, `NFR-05`) to prevent duplicate active room allocations and capacity overruns.
4. It does not involve real-time hardware or safety-critical embedded constraints, so the **Embedded** mode would overestimate complexity.

---

## 3. Software Size Estimation (KLOC)

Since no source code has been written yet, software size is estimated bottom-up from the approved SRS requirements (`FR-01`–`FR-12`, `NFR-01`–`NFR-08`) and Phase 3 UML design, assuming a standard web application stack. These figures are **proposed academic planning assumptions**, not measured lines of code.

| Module / Component | Related Requirements | Est. Size (KLOC) | Relative Tier | Main Functions, Responsibilities & Justification |
| :--- | :--- | :---: | :---: | :--- |
| **Authentication & User Management** | `FR-01`, `NFR-01`, `NFR-02` | **1.0** | Moderate | Login/logout, salted adaptive password hashing (bcrypt/Argon2), session lifecycle, 4-role RBAC guards, and Administrator user/permission CRUD. |
| **Student & SIS Integration** | `FR-02`, `NFR-08` | **1.2** | Moderate–High | Student hostel profile views/management plus external SIS connector, enrollment/eligibility verification, and timeout/error handling without corrupting local records. |
| **Hostel & Room Management** | `FR-03`, `FR-04` | **1.0** | Moderate | CRUD for 4 hostels and 120 rooms (Single/Double/Triple), warden assignment, and validation preventing capacity reduction below active occupancy. |
| **Accommodation & Allocation** | `FR-05`–`FR-08`, `NFR-05` | **2.0** | High | Largest module: student request submission, Warden pending queue, approval/rejection with reason, atomic duplicate-allocation and capacity locking, bed-count updates, and occupancy reports. |
| **Fee Management Integration** | `FR-09`, `NFR-08` | **1.0** | Moderate | External FMS connector, Student ID & status (`Paid`/`Pending`/`Overdue`) validation, non-`Paid` fallback for missing/invalid data, and role-scoped fee views (no payment processing). |
| **Visitor Management** | `FR-10` | **0.8** | Low | Visitor registration linked to active resident students, entry/exit timestamp validation (`exit >= entry`), and Warden log filtering; no external integration or complex state machine. |
| **Complaint & Maintenance** | `FR-11`, `FR-12` | **1.0** | Moderate | Student complaint submission (category, description, active-allocation check), Warden review/assignment, Maintenance Staff task queue, 4-state lifecycle (*Submitted → Assigned → In Progress → Resolved*), progress/resolution notes, and role-scoped visibility. More complex than Visitor Management (0.8 KLOC) due to 3 active actors and a 4-state workflow, but half of Accommodation & Allocation (2.0 KLOC) because it has no external integrations or concurrency locking. |
| **Total Estimated Size** | **All (`FR-01`–`FR-12`)** | **8.0 KLOC** | — | **Exact sum:** $1.0 + 1.2 + 1.0 + 2.0 + 1.0 + 0.8 + 1.0 = \mathbf{8.0\text{ KLOC}}$ |

*Note: Actual source code size may differ once implementation technology and frameworks are selected.*

---

## 4. Basic COCOMO Calculations

Using **Semi-Detached** coefficients:
* $a = 3.0$
* $b = 1.12$
* $c = 2.5$
* $d = 0.35$
* $\text{KLOC} = 8.0$

### 4.1 Effort ($E$)

$$E = a \times (\text{KLOC})^b$$

$$E = 3.0 \times (8.0)^{1.12}$$

Since $(8.0)^{1.12} \approx 10.2674$:

$$E = 3.0 \times 10.2674 = \mathbf{30.80\text{ person-months}}$$

### 4.2 Development Time ($D$)

$$D = c \times (E)^d$$

$$D = 2.5 \times (30.80)^{0.35}$$

Since $(30.80)^{0.35} \approx 3.3186$:

$$D = 2.5 \times 3.3186 = \mathbf{8.30\text{ months}}$$

### 4.3 Average Staffing ($P$)

$$P = \frac{E}{D}$$

$$P = \frac{30.80}{8.30} = \mathbf{3.71\text{ persons}} \quad (\approx 4\text{ full-time equivalent staff})$$

---

## 5. Summary of Results & Interpretation

| Metric | Formula | Calculated Value | Interpretation |
| :--- | :--- | :---: | :--- |
| **Estimated Size** | Bottom-up module estimate | **8.0 KLOC** | Proposed academic size baseline |
| **Effort ($E$)** | $3.0 \times (8.0)^{1.12}$ | **30.80 person-months** | Total labor effort across analysis, design, coding, and testing (equivalent to 1 person working ~30.8 months, or ~3.7 people working 8.3 months) |
| **Duration ($D$)** | $2.5 \times (30.80)^{0.35}$ | **8.30 months** | Expected calendar duration under standard full-time industrial pacing |
| **Average Staffing ($P$)** | $30.80 / 8.30$ | **3.71 persons** | Average full-time equivalent (FTE) team size (~4 people) |

**Reconciliation Between Basic COCOMO, Project Schedule, and Resource Plan:**  
* **Basic COCOMO Model Output:** **30.80 person-months** of effort over **8.30 months** (~180 working days at 21.67 days/month) at **3.71 FTE** average staffing.
* **Proposed Calendar Schedule:** **160 working days** (**32 weeks**, or **~7.38 calendar months**) in [Project_Schedule_and_Gantt_Chart.md](./Project_Schedule_and_Gantt_Chart.md). Parallel module development (`G` and `H`) and parallel QA/DevOps (`J` and `L`) allow the schedule to finish ~0.92 months (~11%) sooner than the unadjusted 8.30-month COCOMO duration—parallelism compresses calendar time, not total labor effort.
* **Resource Plan Effort Reconciliation:** In [Resource_Plan.md](./Resource_Plan.md), the nine project team members across eight role categories deliver **666.0 person-days** across the 160 working days, which equals **30.73 person-months** ($666.0 / 21.67$) at **4.16 FTE** average staffing ($666.0 / 160$). This reconciles within **0.07 person-months (~0.2%)** of COCOMO's **30.80 person-months** (the tiny 0.07 PM difference is due to 0.5-FTE rounding granularity in the time-phased table).

---

## 6. Limitations

1. **Early-Stage Size Uncertainty:** Because no code is written yet, actual KLOC depends heavily on the chosen web framework, libraries, and code generation tools.
2. **Basic COCOMO Simplification:** Basic COCOMO does not adjust for team experience, modern framework productivity, or tool maturity (cost drivers in Intermediate COCOMO).
3. **External Integration Variability:** Actual effort for SIS and Fee Management System connectors depends on the stability and documentation quality of the university's external APIs.
