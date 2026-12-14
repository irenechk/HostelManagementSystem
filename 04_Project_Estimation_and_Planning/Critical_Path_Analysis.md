# Critical Path Analysis (CPM): SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  

---

## 1. Purpose

This document performs **Critical Path Method (CPM)** analysis on the 14 SmartHostel project activities (`A`–`N`) across the **160-working-day** schedule to determine minimum project duration, zero-float critical activities, and float for non-critical activities.

---

## 2. Day-Counting & Formula Convention

To keep the CPM equations exact and beginner-friendly, this analysis uses the **0-based elapsed-working-day convention**:
* $t = 0$ represents the **start of Working Day 1**.
* An activity starting at $\text{ES} = 0$ with $\text{Duration} = 8$ has $\text{EF} = 0 + 8 = 8$, meaning it spans **Working Days 1–8** and finishes at the end of Day 8. Its immediate successor starts at $\text{ES} = 8$ (the start of Working Day 9).

**Standard CPM Equations:**
* **Forward Pass:** $\text{EF} = \text{ES} + \text{Duration}$, where $\text{ES} = \max(\text{EF of all predecessors})$ (or $0$ if no predecessors).
* **Backward Pass:** $\text{LS} = \text{LF} - \text{Duration}$, where $\text{LF} = \min(\text{LS of all successors})$ (or $\text{Total Project Duration}$ for the final activity).
* **Total Float:** $\text{TF} = \text{LS} - \text{ES}$ (equivalently $\text{LF} - \text{EF}$). Activities with $\text{TF} = 0$ are **Critical**.

---

## 3. CPM Network Diagram

```mermaid
flowchart LR
    A["A (8d) [Crit]"] --> B["B (15d) [Crit]"]
    B --> C["C (15d) [Crit]"]
    C --> D["D (10d) [Crit]"]
    D --> E["E (15d) [Crit]"]
    E --> F["F (20d) [Crit]"]
    F --> G["G (24d) [Crit]"]
    F --> H["H (16d) [Float: 8d]"]
    G --> I["I (18d) [Crit]"]
    H --> I
    I --> J["J (15d) [Crit]"]
    I --> L["L (8d) [Float: 17d]"]
    J --> K["K (10d) [Crit]"]
    K --> M["M (5d) [Crit]"]
    L --> M
    M --> N["N (5d) [Crit]"]

    style A fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style B fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style C fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style D fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style E fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style F fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style G fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style I fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style J fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style K fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style M fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style N fill:#fde2e2,stroke:#c53030,stroke-width:2px
    style H fill:#e6fffa,stroke:#2c7a7b,stroke-width:1px
    style L fill:#e6fffa,stroke:#2c7a7b,stroke-width:1px
```

*Legend: Red-bordered nodes (`[Crit]`) form the Critical Path ($\text{TF} = 0$). Teal nodes (`H`, `L`) are non-critical parallel activities with positive float.*

---

## 4. Complete CPM Calculation Table

| Activity | Activity Name | Duration (d) | Predecessors | ES | EF | LS | LF | Total Float (LS − ES) | Critical? |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A** | Project Initiation & Foundation | 8 | — | 0 | 8 | 0 | 8 | 0 | **Yes** |
| **B** | Requirements Engineering & SRS | 15 | A | 8 | 23 | 8 | 23 | 0 | **Yes** |
| **C** | System Design & UML Diagrams | 15 | B | 23 | 38 | 23 | 38 | 0 | **Yes** |
| **D** | Project Estimation & Planning | 10 | C | 38 | 48 | 38 | 48 | 0 | **Yes** |
| **E** | Database Schema & Core Backend | 15 | D | 48 | 63 | 48 | 63 | 0 | **Yes** |
| **F** | Auth, RBAC & SIS/FMS Integrations | 20 | E | 63 | 83 | 63 | 83 | 0 | **Yes** |
| **G** | Allocation, Occupancy & Fee Modules | 24 | F | 83 | 107 | 83 | 107 | 0 | **Yes** |
| **H** | Visitor & Complaint Modules | 16 | F | 83 | 99 | 91 | 107 | **8** | No |
| **I** | Frontend UI Integration (4 Roles) | 18 | G, H | 107 | 125 | 107 | 125 | 0 | **Yes** |
| **J** | System, Concurrency & Integration QA | 15 | I | 125 | 140 | 125 | 140 | 0 | **Yes** |
| **K** | UAT & Defect Resolution | 10 | J | 140 | 150 | 140 | 150 | 0 | **Yes** |
| **L** | CI/CD & Deployment Preparation | 8 | I | 125 | 133 | 142 | 150 | **17** | No |
| **M** | Production Deployment & Rollout | 5 | K, L | 150 | 155 | 150 | 155 | 0 | **Yes** |
| **N** | Project Closure & Handover | 5 | M | 155 | 160 | 155 | 160 | 0 | **Yes** |

---

## 5. Critical Path & Key Findings

* **Critical Path:** `A → B → C → D → E → F → G → I → J → K → M → N`
* **Total Project Duration:** $8 + 15 + 15 + 10 + 15 + 20 + 24 + 18 + 15 + 10 + 5 + 5 = \mathbf{160\text{ working days}}$ (matches the Gantt chart total of 160 working days / 32 weeks / ~7.38 calendar months).
* **Non-Critical Activities & Float:**
  * **Activity H (Visitor & Complaint Modules):** Has **8 working days** of total float ($\text{LS} - \text{ES} = 91 - 83 = 8$), meaning it can slip by up to 8 days without delaying Activity `I` or the overall project.
  * **Activity L (CI/CD & Deployment Preparation):** Has **17 working days** of total float ($\text{LS} - \text{ES} = 142 - 125 = 17$), because QA (`J` + `K` = 25 days) takes 17 days longer than `L` (8 days).
* **Management Implication:** Any delay on `G` (24 days) or `J`/`K` (25 days) directly delays Production Go-Live (`M`) and Final Closure (`N`).
