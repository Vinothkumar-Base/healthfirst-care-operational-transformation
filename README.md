# HealthFirst Care: Operational Transformation

**An end-to-end business analysis case study, from requirements to a live dashboard.**
Individual capstone for the IBM Business Analyst Professional Certificate (Feb 2026), built on a simulated hospital dataset.

🔗 **[Explore the live dashboard (Looker Studio)](https://datastudio.google.com/reporting/3c01215d-16ca-4114-b158-0f875d8b2ee6/page/W5hoF)**

---

## The problem

HealthFirst Care Hospital faced long patient wait times, overbooking, inefficient scheduling and communication breakdowns between departments. The goal was to **cut average wait times by 20%** and improve resource utilisation through process redesign and analytics.

## What the data showed

| Finding | Evidence |
|---|---|
| Appointments are unstable | Only **28%** of 200 appointments were completed; cancellations, no-shows and reschedules each ran at 22–23% |
| Demand clusters in the evening | The **18:00** slot is the busiest (27 visits) and also has elevated cancellations and reschedules, which points to demand clustering rather than a staffing shortage |
| One department drives dissatisfaction | **General Medicine** has the longest average wait (**43.9 min**) and the lowest satisfaction |
| Capacity is being lost | **387 idle resource hours**, or **47%** of achievable capacity at a 75% efficiency target; overall utilisation is 43% |

## Recommendations

1. **Smooth the evening peak** by moving 18:00 appointments into identified schedule gaps.
2. **Redesign the General Medicine workflow** to cut waits and lift satisfaction.
3. **Integrate a Hospital Information System (HIS)** with automated scheduling and real-time resource validation.
4. **Add predictive no-show modelling and demand forecasting** as a next phase.

## What's inside

| Stage | Deliverable | Folder |
|---|---|---|
| 1. Overview | Project context and objectives | [01_Project_Overview](01_Project_Overview) |
| 2. Requirements | Business Requirements Document and Requirements Traceability Matrix | [02_BRD](02_BRD) |
| 3. Stakeholders | Stakeholder matrix, engagement strategy and communication plan | [03_Stakeholder_Analysis](03_Stakeholder_Analysis) |
| 4. Scope | Scope statement, change control and approval governance | [04_Scope_Management](04_Scope_Management) |
| 5. Process | AS-IS and TO-BE BPMN swimlane models (scheduling, check-in, discharge, communication) | [05_Process_Mapping](05_Process_Mapping) |
| 6. Risk | Risk register, SWOT, risk matrix and mitigation plan | [06_Risk_Management](06_Risk_Management) |
| 7. Data | Excel data cleaning and analysis report, Looker Studio dashboard | [07_Data_Analysis_and_Dashboard](07_Data_Analysis_and_Dashboard) |
| 8. Insights | Dashboard insights and strategic recommendations report | [08_Key_Insights](08_Key_Insights) |

## How it was built

- **Excel:** removed duplicates, standardised dates and times, imputed missing values, joined datasets with INDEX-MATCH, and ran pivot-table analysis.
- **Looker Studio:** four pages (Overview, CSAT, Scheduling, Resource Utilization), with derived status flags, hour-of-day fields, utilisation and capacity-leakage metrics, and department and resource-type filters.
- **Business analysis:** requirements elicitation, stakeholder analysis, BPMN process modelling, scope governance, and risk assessment.

## Skills demonstrated

Requirements gathering · Stakeholder management · Process modelling (BPMN) · Risk management · Data cleaning · KPI design · Dashboarding · Data storytelling

---

*Author: Vinothkumar Vijayan · [Portfolio](https://vinothkumar-base.github.io/vinothkumar-portfolio/) · [LinkedIn](https://linkedin.com/in/vinothkumarvijayan)*
