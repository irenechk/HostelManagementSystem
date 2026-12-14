# Project Estimation and Planning Summary: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  
**Status:** Complete (Historical Phase 4 Summary — Phases 5–7 subsequently completed)  

---

## 1. Purpose

This summary consolidates the corrected **Phase 4** estimation, scheduling, resource planning, and risk register results for **SmartHostel**, confirming internal consistency across all Phase 4 documents and alignment with the approved **Phase 1–3** baseline.

---

## 2. COCOMO Estimation Results

* **Selected Mode:** **Semi-Detached** ($a=3.0, b=1.12, c=2.5, d=0.35$), justified by medium system complexity, two external university integrations (SIS and Fee Management System), 4-role RBAC, and concurrent allocation integrity rules.
* **Module-Level KLOC Breakdown (Proposed Academic Planning Assumption):**
  * Authentication & User Management: **1.0 KLOC**
  * Student & SIS Integration: **1.2 KLOC**
  * Hostel & Room Management: **1.0 KLOC**
  * Accommodation & Allocation: **2.0 KLOC**
  * Fee Management Integration: **1.0 KLOC**
  * Visitor Management: **0.8 KLOC**
  * Complaint & Maintenance: **1.0 KLOC**
* **Total Estimated Size:** **8.0 KLOC** (no implemented source code exists yet).
* **Effort ($E$):** **30.80 person-months** ($3.0 \times 8.0^{1.12}$).
* **Development Duration ($D$):** **8.30 months** ($2.5 \times 30.80^{0.35}$).
* **Average Staffing ($P$):** **3.71 FTE** ($30.80 / 8.30$).

---

## 3. Project Schedule & Critical Path

* **Proposed Schedule:** **160 working days** (**32 weeks**, or **~7.38 calendar months**), anchored to **Monday, 2027-01-04** (Day 1) excluding weekends, with 8 milestones (`M1`–`M8`).
* **Relationship to COCOMO Duration:** The 160-working-day (~7.38-month) schedule aligns closely with the 8.30-month Basic COCOMO baseline, achieving a modest ~0.92-month (~11%) reduction through parallel development (`G` and `H` with two Backend Developers) and parallel QA/DevOps (`J` and `L`).
* **Critical Path:** `A → B → C → D → E → F → G → I → J → K → M → N`
* **Critical Path Duration:** **160 working days** (all 12 critical activities have Total Float = 0; non-critical activities `H` and `L` have 8 and 17 days of float, respectively).

---

## 4. Resource Planning Summary

* **Total Planned Effort:** **666.0 person-days**, equivalent to **30.73 person-months** (at 21.67 working days/month).
* **Time-Weighted Average Staffing:** **4.16 FTE** (`666.0 / 160` working days) across 8 specialist role categories (nine project team members including 2 Backend Developers).
* **Reconciliation with COCOMO (`30.80 PM`, `3.71 FTE`):** Total planned effort (**30.73 PM**) reconciles within **0.07 PM (~0.2%)** of Basic COCOMO (**30.80 PM**). Average planned staffing (**4.16 FTE**) is 0.45 FTE higher than COCOMO's **3.71 FTE** because ~30.8 PM of effort is delivered across 160 working days (~7.38 months) rather than 8.30 months via parallel execution (`G` \|\| `H` and `J` \|\| `L`).

---

## 5. Risk Management Summary

* **Risk Register ([Risk_Register.md](./Risk_Register.md)):** Contains **12 scored risks** (`R-01`–`R-12`) using $\text{Score} = P \times I$ (1–5 scale):
  * **High Priority (15–25):** 3 risks (`R-04` SIS Failure: 16; `R-01` Duplicate Allocations: 15; `R-02` Capacity Overrun: 15).
  * **Medium Priority (8–14):** 9 risks (`R-03`, `R-05`–`R-12`, scores 8–12).
  * **Low Priority (1–7):** 0 risks.
* **RMMM Status:** Per Case Study No. 167, **Risk Mitigation, Monitoring, and Management (RMMM)** was deferred from Phase 4 as a separate deliverable and has subsequently been completed in **Phase 6 ([06_Risk_Management/](../06_Risk_Management/))**.

---

## 6. Verification & Baseline Integrity

* **WBS Numbering:** Root `1.0` → lifecycle phases `1.1`–`1.8` → work packages `1.1.1`–`1.8.1`, matching between the Mermaid tree and WBS table.
* **Resource Plan Consistency:** Period-by-period person-days sum to 666.0 person-days (30.73 PM), reconciling within 0.2% of COCOMO's 30.80 PM.
* **Previous Phases Unchanged:** Phases 1, 2, and 3 (4 hostels, 120 rooms, 260 beds, 4 user roles, 12 FRs, 8 NFRs, 4 UML diagrams) remain completely intact.
* **Mermaid Note:** `mmdc` is not installed in the workspace environment; Mermaid diagrams were checked structurally in source rather than rendered headlessly.
