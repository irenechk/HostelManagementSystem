# Risk Register: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 4 – Project Estimation and Planning  

---

## 1. Purpose

This Risk Register identifies potential technical, operational, integration, and project-management risks for **SmartHostel**, scoring each by **Probability** and **Impact** to support proactive monitoring. *(Note: Case Study No. 167 lists both **Risk Register** and **Risk Mitigation, Monitoring, and Management (RMMM)** as separate deliverables. This Risk Register is completed in Phase 4, while the separate **RMMM** deliverable remains pending for **Phase 6 (`06_Risk_Management/`)**.)*

---

## 2. Scoring Scale & Priority Bands

* **Probability ($P$):** `1` (Very Low) to `5` (Very High)
* **Impact ($I$):** `1` (Negligible) to `5` (Critical / Project-Threatening)
* **Risk Score:** $\text{Risk Score} = P \times I$ (Range: `1` to `25`)

| Risk Score Range | Priority Band | Management Attention |
| :---: | :---: | :--- |
| **15 – 25** | **High** | Immediate mitigation planning and continuous tracking |
| **8 – 14** | **Medium** | Active monitoring and scheduled preventive controls |
| **1 – 7** | **Low** | Periodic review during phase gates |

---

## 3. Risk Register Table

| Risk ID | Risk Description | Category | Prob ($P$) | Impact ($I$) | Score ($P \times I$) | Priority | Risk Owner | Trigger / Warning Sign |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **R-01** | **Duplicate active room allocations** occur during concurrent Warden approvals for the same student. | Technical / Data Integrity | 3 | 5 | **15** | **High** | Backend / DB Developer | Race-condition failures or missing unique active-allocation DB constraints during testing |
| **R-02** | **Room capacity overrun** allows more occupants than configured bed capacity (1, 2, or 3). | Technical / Data Integrity | 3 | 5 | **15** | **High** | Backend / DB Developer | Discrepancy between `occupiedBeds` count and active allocation rows |
| **R-03** | **Incorrect room allocation** assigns an ineligible (SIS-inactive) student or bypasses Warden approval. | Operational / Logic | 2 | 5 | **10** | **Medium** | Backend Developer | Allocations created without `Approved` request state or missing SIS check |
| **R-04** | **SIS integration failure or unavailability** blocks student eligibility verification during peak admissions. | External Integration | 4 | 4 | **16** | **High** | Backend Developer | High timeout/error rates from SIS endpoint or delayed SIS interface specs |
| **R-05** | **Fee Management integration failure or malformed data** causes missing/invalid fee statuses to be misinterpreted. | External Integration | 3 | 4 | **12** | **Medium** | Backend Developer | Missing `Student ID`, unrecognized status strings, or FMS connection timeouts |
| **R-06** | **Unauthorized role-based access** allows students or maintenance staff to view/modify restricted records. | Security | 2 | 5 | **10** | **Medium** | Backend Developer | Missing route/role guards discovered during RBAC matrix inspection |
| **R-07** | **Data loss or corruption** due to hardware failure or missed daily backups. | Operational / Recovery | 2 | 5 | **10** | **Medium** | DevOps Engineer | Backup job failures or failed restoration drill exceeding RPO 24h / RTO 4h |
| **R-08** | **Delayed complaint resolution** due to unclear Warden assignment or unmonitored Maintenance Staff queues. | Operational | 3 | 3 | **9** | **Medium** | Business Analyst / QA | Complaints remaining in `Submitted` or `Assigned` state beyond expected review cycles |
| **R-09** | **Schedule delays on Critical Path** (especially Allocation/Fee module `G` or QA `J`) push Go-Live past Day 160. | Project Management | 3 | 4 | **12** | **Medium** | Project Manager | Milestone `M5` or `M6` slipping behind planned completion dates |
| **R-10** | **Incorrect KLOC size estimation** causes actual development effort to exceed the 30.80 person-month baseline. | Estimation | 3 | 3 | **9** | **Medium** | Project Manager | Module code size or complexity growing significantly beyond 8.0 KLOC |
| **R-11** | **Resource unavailability** (developer or QA absence during peak Phase 5–6) reduces team capacity. | Resource | 2 | 4 | **8** | **Medium** | Project Manager | Unplanned team member absence during zero-float critical activities |
| **R-12** | **Deployment failure** during production rollout disrupts campus availability (`NFR-04` < 99.5%). | Deployment / DevOps | 2 | 4 | **8** | **Medium** | DevOps Engineer | Environment mismatch between staging and production during `L` or `M` |

---

## 4. Risk Probability–Impact Visualization

```mermaid
quadrantChart
    title SmartHostel Risk Matrix (Probability vs Impact)
    x-axis Low Probability --> High Probability
    y-axis Low Impact --> High Impact
    quadrant-1 High Priority (Monitor Closely)
    quadrant-2 Medium-High (Preventive Controls)
    quadrant-3 Low Priority (Routine Review)
    quadrant-4 Medium (Operational Monitoring)
    R-04 SIS Failure: [0.80, 0.80]
    R-01 Duplicate Alloc: [0.60, 0.95]
    R-02 Capacity Overrun: [0.60, 0.95]
    R-05 FMS Data Error: [0.60, 0.78]
    R-09 Schedule Delay: [0.60, 0.78]
    R-03 Wrong Alloc: [0.40, 0.92]
    R-06 Unauthorized Access: [0.40, 0.92]
    R-07 Data Loss: [0.40, 0.92]
    R-08 Complaint Delay: [0.60, 0.58]
    R-10 Size Estimate: [0.60, 0.58]
    R-11 Resource Loss: [0.40, 0.75]
    R-12 Deploy Failure: [0.40, 0.75]
```

---

## 5. Analysis of Top Risks

1. **`R-04` (SIS Integration Failure — Score 16, High):** Because active SIS enrollment is a strict precondition for accommodation requests (`FR-02`, `FR-05`), SIS downtime or late API documentation directly stalls admissions. Early mock stubs (`L` / `J`) and graceful error handling (`NFR-08`) are essential.
2. **`R-01` & `R-02` (Duplicate Allocations & Capacity Overrun — Score 15, High):** These directly threaten SmartHostel's primary business objective (`OBJ-3`). Both must be enforced via database-level unique/check constraints and atomic transactions (`NFR-05`) rather than UI checks alone.
3. **`R-05` & `R-09` (FMS Data Errors & Critical-Path Slippage — Score 12, Medium):** Strict validation of fee records (never defaulting missing data to `Paid`) and protecting critical-path Activity `G` (24 days) are key to on-time, accurate delivery.
