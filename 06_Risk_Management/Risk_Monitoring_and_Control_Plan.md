# Risk Monitoring and Control Plan: SmartHostel

**Project Title:** SmartHostel – University Hostel and Accommodation Management System  
**Case Study Number:** 167  
**Phase:** Phase 6 – Risk Management and RMMM  

---

## 1. Monitoring Objectives

Continuous risk monitoring ensures that **SmartHostel** risks (`R-01`–`R-12`) are tracked throughout the 160-working-day schedule so warning signs are detected early, mitigation progress is verified, contingency plans are triggered promptly, and residual exposure remains controlled.

---

## 2. Risk Monitoring Process

The project team follows a repeatable 10-step monitoring cycle:
1. Review the Phase 4 [Risk_Register.md](../04_Project_Estimation_and_Planning/Risk_Register.md).
2. Check each risk's current status.
3. Inspect warning indicators and observable triggers.
4. Evaluate changes in Probability ($P$) or Impact ($I$).
5. Verify mitigation action progress against schedule milestones.
6. Activate contingency actions from the [RMMM Plan](./Risk_Mitigation_Monitoring_and_Management_Plan.md) when a trigger occurs.
7. Escalate High/Critical or critical-path threats.
8. Update risk records using the Risk Review Record Template.
9. Communicate updates to stakeholders.
10. Close risks only after verification (e.g., passing QA/UAT) confirms the threat no longer applies.

---

## 3. Proposed Risk Monitoring Schedule

*(Note: These frequencies are proposed project-management arrangements for the SmartHostel team, not confirmed university policies.)*

| Monitoring Activity | Proposed Frequency | Responsible Role |
| :--- | :--- | :--- |
| **High-risk review (`R-01`, `R-02`, `R-04`)** | Weekly | Project Manager & Risk Owners |
| **Medium-risk review (`R-03`, `R-05`–`R-12`)** | Biweekly | Assigned Risk Owners |
| **Schedule & critical-path review (`R-09`)** | Weekly | Project Manager |
| **Technical & security review (`R-01`–`R-03`, `R-06`)** | During design/code reviews & QA (`WBS 1.5`–`1.6`) | Backend / DB Developer & QA Lead |
| **Integration review (`R-04`, `R-05`)** | During integration planning, dev & QA (`WBS 1.5.2`, `1.6.1`) | Backend Developer & IT Contacts |
| **Overall milestone risk review** | At each milestone (`M1`–`M8`) | Project Manager |

---

## 4. Risk Triggers and Warning Indicators (`R-01` to `R-12`)

| Risk ID | Warning Indicator | Observable Trigger Condition | Monitoring Method | Frequency | Responsible Owner | Required Action |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **R-01** | Concurrent allocation test errors or missing DB unique index | $>0$ duplicate active allocations in `TC-ALLOC-009` or schema audit | DB constraint inspection & concurrency tests | Weekly (Phases 5–6) | Backend / DB Developer | Block release; enforce atomic DB unique index |
| **R-02** | Mismatch between `occupiedBeds` and active allocation rows | `occupiedBeds > bedCapacity` or count mismatch $>0$ | DB integrity query & `TC-ALLOC-008`/`009` | Weekly (Phases 5–6) | Backend / DB Developer | Halt allocation endpoint; fix atomic `CHECK` & lock |
| **R-03** | Allocations without `Approved` request or SIS check | $\ge 1$ allocation created for inactive SIS student or `Pending` request | Audit log & workflow tests (`TC-ALLOC-002`, `004`) | Biweekly / QA | Backend Developer | Revoke test record; enforce service state guard |
| **R-04** | SIS endpoint timeouts, errors, or delayed API specs | SIS error/timeout rate $>5\%$ or spec delayed past Day 63 (`E`) | Integration logs & mock/staging health checks | Weekly | Backend Developer | Switch to Mock SIS stub; escalate to SIS Contact |
| **R-05** | Malformed FMS payloads or mismatched Student IDs | $\ge 1$ unrecognized fee status or ID mismatch in sync logs | Payload validation logs & `TC-FEE-004`–`007` | Biweekly / QA | Backend Developer | Flag *Unverified* (never `Paid`); alert FMS Contact |
| **R-06** | Unprotected routes or cross-hostel/role data leaks | Any unauthorized request returning `200 OK` in `TC-NFR-002` | RBAC matrix test & code review | During code review & QA | Backend Developer | Disable route; apply RBAC middleware guard |
| **R-07** | Failed daily backup job or slow restore drill | $\ge 1$ missed daily backup or restore $>4\text{h}$ RTO (`TC-NFR-007`) | Automated backup logs & recovery drill | Weekly / Pre-Go-Live | DevOps Engineer | Re-run backup; verify storage & restore script |
| **R-08** | Growing backlog of `Submitted`/`Assigned` complaints | Complaints unreviewed/unassigned beyond target review window | Complaint queue aging report & UAT | Biweekly | Business Analyst / QA | Review Warden/Maintenance queue filters & routing |
| **R-09** | Critical-path task (`G`, `I`, `J`, `K`) behind baseline | Critical task slips $>2$ working days or `M5`/`M6` at risk | Weekly Gantt & CPM progress tracking | Weekly | Project Manager | Shift second Backend Dev from `H` (8d float) to `G` |
| **R-10** | Module LOC or effort trending above 8.0 KLOC / 666 PD | Actual effort variance $>10\%$ at `F` or `G`/`H` completion | Effort timesheet & module complexity review | At `M5` & biweekly | Project Manager | Enforce scope exclusions; prioritize `Must Have` |
| **R-11** | Planned/unplanned contributor absence | Key contributor absent $>2$ days during critical-path work | Team attendance & sprint/task tracking | Weekly | Project Manager | Reallocate float from `H`/`L`; pair coverage |
| **R-12** | Staging vs. production config drift or failed dry-run | Staging deployment fails health check during `L` (8d) | CI/CD pipeline & staging verification logs | During `L` & `M` | DevOps Engineer | Fix env mismatch before `M`; prepare rollback |

---

## 5. Risk Status Tracking

* **Open:** Risk identified in the Risk Register; mitigation not yet started.
* **Monitoring:** Mitigation controls are active; risk is tracked routinely for warning indicators.
* **Mitigation in Progress:** Preventive actions (e.g., DB constraints, mock stubs) are actively being built or tested.
* **Triggered:** Observable trigger condition has occurred; immediate response required.
* **Contingency Activated:** Pre-planned contingency/fallback action from the RMMM Plan is underway.
* **Escalated:** Risk exceeds owner authority or threatens critical path/security and has been escalated to PM or Sponsor.
* **Closed:** Risk no longer applies (e.g., passed UAT/deployment) and closure is approved by the Project Manager.

---

## 6. Risk Review and Reassessment

During scheduled reviews, Risk Owners and the Project Manager reassess each active risk using the **Phase 4 scoring scale** ($P$: 1–5, $I$: 1–5, $\text{Score} = P \times I$; High: 15–25, Medium: 8–14, Low: 1–7):
1. Check whether implemented mitigations reduced $P$ or $I$.
2. Recalculate $\text{Score} = P \times I$ and update priority band if changed.
3. Evaluate qualitative residual exposure and adjust monitoring frequency if needed.

---

## 7. Risk Communication

* **Audience:** Project Manager, Technical/QA Leads, Business Analyst, and (for escalated/external issues) University Management and SIS/FMS Contacts.
* **Content:** Current status, score changes, triggered indicators, mitigation progress, and required escalations.
* **Cadence:** Weekly summary for High/critical-path risks; milestone summary at `M1`–`M8`; immediate ad-hoc notice for newly triggered Critical/High risks.

---

## 8. Risk Review Record Template

*(Template ready for future execution; no historical review records are fabricated here.)*

| Field | Entry |
| :--- | :--- |
| **Review Date** | *(YYYY-MM-DD)* |
| **Risk ID** | *(e.g., R-01)* |
| **Current Status** | *(Open / Monitoring / Mitigation in Progress / Triggered / Contingency Activated / Escalated / Closed)* |
| **Previous Risk Score ($P \times I$)** | *(e.g., 3 × 5 = 15)* |
| **Current Risk Score ($P \times I$)** | *(e.g., 2 × 5 = 10)* |
| **Warning Signs Observed** | *(None / Describe indicator)* |
| **Mitigation Progress** | *(Describe completed/pending preventive actions)* |
| **Action Required** | *(Continue monitoring / Execute contingency / Escalate)* |
| **Responsible Owner** | *(Role name)* |
| **Next Review Date** | *(YYYY-MM-DD)* |
