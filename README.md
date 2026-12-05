# IT Service Management (ITSM) System

**A ServiceNow-based IT Service Management solution for DSnow Solutions.**

## 1. Project Overview

The IT Service Management (ITSM) System is a ServiceNow-based project designed for a fictional mid-sized IT services company, DSnow Solutions.

The project aims to streamline IT support operations by providing a centralized platform for managing incidents, recurring problems, change requests, service-level agreements (SLAs), equipment requests, and operational reporting.

## 2. Business Problem

DSnow Solutions previously relied on emails, phone calls, and spreadsheets to manage IT support activities. This resulted in:

- Difficulty tracking incidents and their progress.
- Repeated technical issues without structured root cause analysis.
- Limited control over IT infrastructure changes.
- Lack of centralized SLA monitoring.
- Manual equipment request and fulfillment processes.
- Difficulty generating operational reports.

## 3. Project Objectives

- Centralize IT service management activities.
- Improve incident tracking and assignment.
- Identify and manage recurring problems.
- Establish a structured change management process.
- Monitor SLA performance.
- Provide an employee equipment request process.
- Improve operational visibility through reports and dashboards.

## 4. Technologies and Platform

- ServiceNow Platform
- ServiceNow ITSM
- Service Catalog
- Platform Analytics
- JavaScript (ServiceNow Client Scripts)
- ServiceNow Update Sets

## 5. Key Features Implemented

### Incident Management
- Incident creation and tracking.
- Assignment rules for IT Support.
- Priority calculation based on impact and urgency.
- Hardware incident guidance using an onChange Client Script.
- Hardware description validation using an onSubmit Client Script.
- Incident investigation and work notes.

### Problem Management
- Problem creation and assignment.
- Linking related incidents to a problem.
- Root cause analysis.
- Workaround and cause documentation.
- Fix implementation and problem reanalysis.

### Change Management
- Normal change request creation.
- Change planning and risk assessment.
- Implementation and backout plans.
- Approval workflow and CAB approvals.
- Implementation, review, and closure.

### SLA Management
- Priority-based response and resolution SLAs.
- SLA monitoring and breach tracking.
- Validation of SLA records across different priorities.

### Service Catalog and Request Fulfillment
- Created an IT equipment request catalog item.
- Configured equipment type, business justification, and quantity variables.
- Implemented quantity validation using a Catalog Client Script.
- Configured conditional mandatory justification for laptop requests using a Catalog UI Policy.
- Created a dedicated equipment fulfillment execution plan.
- Configured assessment and fulfillment catalog tasks.
- Restricted catalog item availability using User Criteria.
- Tested the complete request fulfillment lifecycle.

### Reporting and Dashboard
Created an ITSM Operations Dashboard containing 10 visualizations:

1. Incident Summary by Priority
2. Incident Summary by State
3. Problem Summary by State
4. Change Request Summary by State
5. Equipment Request Summary by State
6. SLA Summary by Stage
7. Active Incident Count
8. Open Problem Count
9. Open Change Request Count
10. Breached SLA Count

## 6. Testing and Validation

The project includes practical testing of:

- Incident assignment and priority calculation.
- Client Script behavior and validation.
- Problem and related incident lifecycle.
- Change request approvals and implementation.
- SLA attachment and breach records.
- Catalog variable validation.
- Conditional mandatory fields.
- Catalog access restrictions.
- Equipment request assessment and fulfillment.
- Dashboard visualization creation.

## 7. Known Limitations

- Change scheduling conflict detection remained unresolved during testing.
- An existing `IP-Router-1` configuration item was selected because a suitable wireless access point CI was unavailable.
- Dashboard visualizations use standard instance tables and may include sample records, not only DSnow-specific records.
- Equipment request fulfillment uses configured catalog tasks and manual processing.

These limitations are documented to distinguish tested functionality from areas requiring further development.

## 8. Project Structure

```text
IT-Service-Management-ITSM-System/
│
├── README.md
│
├── screenshots/
│   ├── incident-management/
│   ├── problem-management/
│   ├── change-management/
│   ├── sla-management/
│   ├── service-catalog/
│   └── dashboard/
│
└── documentation/
    └── project-report.pdf
```

## 9. Project Information

- **Project:** IT Service Management (ITSM) System
- **Platform:** ServiceNow
- **Organization:** DSnow Solutions (Fictional)
- **Project Type:** Hands-on Learning and Portfolio Project
- **Status:** Core implementation and functional testing completed.
  
## 10. Disclaimer

This is an educational portfolio project developed in a personal ServiceNow Developer Instance (PDI) using fictional company and employee information. It is not a production deployment.
