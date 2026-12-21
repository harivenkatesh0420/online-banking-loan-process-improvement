# Online Banking Loan Application Process Improvement

A Business Analysis portfolio case study that examines an online personal-loan application process, identifies where it breaks down, and recommends improvements, from stakeholder analysis through to requirements, UAT scenarios and KPIs.

> **Please read first: this is a simulated case study.**
> The bank, its process and its stakeholders are hypothetical. No real bank, customer data or stakeholder interviews were used. Every finding, root cause and business impact in this repository is a hypothesis that would need validating in a real project. The UAT scenarios are written but **not executed**, and no KPI baselines or improvement results exist.

---

## Business problem

A hypothetical retail bank is concerned about incomplete loan applications and a high number of customer enquiries about application status. The causes, frequency and business impact were not known at the start, so the project investigates before recommending a solution.

**Objectives**
- Document the current (As-Is) application process
- Identify bottlenecks, rework and communication gaps
- Gather and prioritise stakeholder requirements
- Design an improved future-state (To-Be) process
- Define acceptance tests and performance indicators

**In scope:** online personal-loan application submission, document and information completeness checks, application status communication, and handoffs between loan operations, credit assessment and compliance.

**Out of scope:** changing credit approval policy, making lending decisions, building a production application, and claiming real-world results.

## Approach

| Step | What was done |
|---|---|
| 1. Initiate | Project charter with scope, assumptions, success measures and definition of done |
| 2. Stakeholder analysis | Stakeholder register (6 groups), interview plan, interview questions, and simulated interview findings |
| 3. Current state | As-Is process map and pain point analysis (5 pain points) |
| 4. Root cause | 5 Whys analysis for each pain point |
| 5. Gap analysis | Current state vs desired future state for each pain point |
| 6. Requirements | Requirements register (5 business, 8 functional and 4 non-functional requirements), 13 user stories with acceptance criteria |
| 7. Future state | To-Be process map |
| 8. Validation design | 16 UAT scenarios and 5 KPI definitions, with each KPI linked to the pain points it monitors |
| 9. Recommend | 5 recommendations with implementation roadmap, risks and dependencies |

## Process maps

**As-Is process**

![As-Is process map](02_Process_Maps/06_As-Is_Process_Map.png)

**To-Be process**

![To-Be process map](02_Process_Maps/12_To-Be_Process_Map.png)

## Key findings (hypothetical)

| ID | Pain point | Suspected root cause | Recommendation |
|---|---|---|---|
| PP-01 | Incomplete application submissions | Document-validation requirements and system controls may be too weak to catch missing or invalid documents before submission | Clearer document guidance and validation at submission |
| PP-02 | Repetitive manual verification | No shared record of completed verifications across departments | Reusable, role-restricted verification records |
| PP-03 | Delays during departmental handoffs | Handoff and work-distribution rules not clearly defined; coordination is manual | Defined application ownership and handoff tracking |
| PP-04 | Compliance-related rework | Compliance review standards and controls not embedded earlier in the process | Standard compliance criteria and exception handling |
| PP-05 | Limited application status visibility | Tracking and notification requirements not specified | Status tracking and applicant notifications |

## Traceability

Each pain point can be followed through to the requirements, user stories and test scenarios that address it.

| Pain point | Requirements | User stories | UAT scenarios | Recommendation |
|---|---|---|---|---|
| PP-01 | BR-01, SR-01, SR-02, NFR-03 | US-01 to US-03 | UAT-01 to UAT-04, UAT-15 | 1 |
| PP-02 | BR-02, SR-03, NFR-01 | US-04, US-05 | UAT-05, UAT-06, UAT-13 | 2 |
| PP-03 | BR-03, SR-04, SR-05, NFR-01, NFR-02 | US-06 to US-08 | UAT-07, UAT-08, UAT-13, UAT-14 | 3 |
| PP-04 | BR-04, SR-06, NFR-02 | US-09, US-10 | UAT-09, UAT-10, UAT-14 | 4 |
| PP-05 | BR-05, SR-07, SR-08, NFR-01, NFR-03, NFR-04 | US-11 to US-13 | UAT-11, UAT-12, UAT-13, UAT-15, UAT-16 | 5 |

The non-functional requirements are tested through UAT-13 (NFR-01, role-based access), UAT-14 (NFR-02, audit record), UAT-15 (NFR-03, clear messages and status wording) and UAT-16 (NFR-04, status availability), and have no user stories.

## Proposed KPIs

| KPI | Desired direction |
|---|---|
| Application completeness rate | Increase |
| Average application processing time | Decrease |
| Applications returned for missing information | Decrease |
| Manual follow-ups per application | Decrease |
| Customer status-enquiry volume | Decrease |

Each KPI has a formula, data source, reporting frequency and proposed owner, and is linked to the pain points, requirements and recommendations it relates to (see `14_KPI_Definitions`). No baselines or targets are set, because no real data exists.

## Repository contents

**01_Project_Documentation**

| # | Document |
|---|---|
| 01 | [Project Charter](01_Project_Documentation/01_Project_Charter.docx) |
| 02 | [Stakeholder Register](01_Project_Documentation/02_Stakeholder_Register.xlsx) |
| 03 | [Stakeholder Interview Plan](01_Project_Documentation/03_Stakeholder_Interview_Plan.docx) |
| 04 | [Stakeholder Interview Questions](01_Project_Documentation/04_Stakeholder_Interview_Questions.docx) |
| 05 | [Stakeholder Findings](01_Project_Documentation/05_Stakeholder_Findings.docx) |
| 09 | [Gap Analysis](01_Project_Documentation/09_Gap_Analysis.docx) |
| 10 | [Requirements Register](01_Project_Documentation/10_Requirements_Register.docx) |
| 11 | [User Stories and Acceptance Criteria](01_Project_Documentation/11_User_Stories_and_Acceptance_Criteria.docx) |
| 13 | [UAT Scenarios](01_Project_Documentation/13_UAT_Scenarios.docx) |
| 14 | [KPI Definitions](01_Project_Documentation/14_KPI_Definitions.docx) |
| 15 | [Final Recommendations](01_Project_Documentation/15_Final_Recommendations.docx) |

**02_Process_Maps**

| # | Document |
|---|---|
| 06 | [As-Is Process Map](02_Process_Maps/06_As-Is_Process_Map.drawio) |
| 12 | [To-Be Process Map](02_Process_Maps/12_To-Be_Process_Map.drawio) |

**03_Analysis_and_Testing**

| # | Document |
|---|---|
| 07 | [Pain Point Analysis](03_Analysis_and_Testing/07_Pain_Point_Analysis.docx) |
| 08 | [Root Cause Analysis](03_Analysis_and_Testing/08_Root_Cause_Analysis.docx) |

## Limitations

- No real stakeholder interviews, process observations or system assessments were carried out
- No operational data was analysed, so all impacts and root causes are hypotheses
- Requirements and recommendations have not been reviewed by a real organisation
- UAT scenarios have not been executed (16 of 16 pending)
- No implementation took place, and no improvement has been measured

## Skills demonstrated

Process mapping (As-Is and To-Be) · Stakeholder analysis · Pain point and root cause analysis · Gap analysis · Business and functional requirements · User stories and acceptance criteria · UAT planning · KPI definition · Recommendations and roadmap

**Tools:** draw.io, Microsoft Word, Microsoft Excel

## Author

Hari Venkatesh
