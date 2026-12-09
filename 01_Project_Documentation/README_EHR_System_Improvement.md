# EHR System Improvement – Healthcare Business Analyst Portfolio Project

## Project Overview
This is a simulated Healthcare Business Analyst portfolio project based on a fictional hospital, Medicare Multispecialty Hospital. It explores improvements to patient registration, clinical documentation, laboratory result management, auditability, and safe encounter prepopulation.

The project demonstrates business analysis activities across discovery, requirements analysis, workflow design, Agile planning, dashboard analysis, and user acceptance testing (UAT).

> **Important:** This is a portfolio simulation using synthetic data. The proposed EHR changes were not implemented in a live hospital. Requirements and workflows would need stakeholder review and approval before implementation. Dashboard UAT validates the Power BI dashboard, not a live EHR system.

## Business Problem
The simulated hospital scenario focuses on opportunities to improve:
- Patient registration and potential duplicate-record identification
- Completeness of clinical encounter documentation
- Clinician verification and use of EHR prepopulation
- Laboratory order tracking, acknowledgement, and result-status visibility
- Identification of critical results and escalation status
- Operational visibility through management dashboards

## Project Objectives
- Document current-state (AS-IS) and proposed future-state (TO-BE) workflows.
- Identify process gaps and business requirements.
- Prepare Business Requirements and Functional Requirements documentation.
- Translate requirements into user stories and acceptance criteria.
- Organise sprint planning and requirements traceability evidence.
- Develop a Power BI dashboard using synthetic data.
- Prepare and execute dashboard UAT test cases.

## Scope Areas
1. Patient registration and potential duplicate records
2. Clinical workflow and documentation
3. Laboratory workflow and result-status monitoring
4. Auditability and safe use of prepopulated information
5. Operational reporting and dashboard analysis

## Tools and Deliverables

| Area | Tools / Deliverables |
|---|---|
| Business analysis | Project charter, business case, stakeholder analysis, discovery notes, gap analysis |
| Process modelling | AS-IS and TO-BE workflow diagrams |
| Requirements | BRD, FRD, user stories, acceptance criteria, requirements traceability matrix |
| Agile planning | Jira project evidence, sprint planning, readiness and dependency documents |
| Data analysis | Power BI dashboard using synthetic data |
| Testing | Dashboard UAT test plans, results, and evidence screenshots |
| Documentation | Final project summary and handover |

## Power BI Dashboard
The portfolio dashboard contains three pages:

### 1. Executive Overview
A high-level view of patient registrations, clinical encounters, potential duplicate records, documentation completeness, laboratory orders, result statuses, and average laboratory turnaround time.

### 2. Clinical Workflow & Documentation
Shows clinical encounter documentation status, documentation completeness by department, average documentation time, clinician verification, and EHR prepopulation usage.

### 3. Laboratory Workflow Analysis
Shows laboratory orders by test type, average turnaround time by test type, acknowledgement status, critical results, and escalation status. A test-type slicer supports interactive filtering.

## Dashboard UAT Summary
The recorded dashboard UAT included:
- 9 Executive Overview and Clinical Workflow dashboard tests
- 7 Laboratory Workflow dashboard tests

**Total: 16 dashboard test cases recorded as passed.**

These results apply to the Power BI dashboard and its synthetic dataset. They do not represent testing of a live EHR application.

## Key Portfolio Skills Demonstrated
- Healthcare process analysis
- Stakeholder and requirements analysis
- AS-IS / TO-BE workflow modelling
- BRD and FRD documentation
- User stories and acceptance criteria
- Agile sprint planning and dependency tracking
- Requirements traceability
- Power BI dashboard development and data interpretation
- UAT planning, execution, and evidence documentation

## Assumptions and Limitations
- The hospital and project scenario are fictional.
- The dashboard uses synthetic data for demonstration.
- Findings are illustrative, not actual hospital performance.
- Proposed workflows, requirements, permissions, audit controls, notification routing, and escalation ownership require stakeholder validation.
- No live EHR implementation, production integration, or real-world performance improvement is claimed.

## Suggested Repository Structure

```text
EHR-System-Improvement/
├── README.md
├── 01_Project_Documentation/
├── 02_Workflow_Diagrams/
├── 08_Jira_Agile_Project_Evidence/
├── Power BI Dashboard/
└── UAT Evidence/
```

## Portfolio Disclaimer
This project was created for learning and portfolio demonstration to showcase healthcare business analysis practices. All sample data is synthetic, and all proposed system changes are conceptual.
