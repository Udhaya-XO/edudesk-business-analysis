# Proposed user acceptance test plan

[← Project overview](../README.md)

**Purpose:** validate the business workflows and reporting definitions before considering operational use.

**Preconditions:** isolated development environment with synthetic test data; agreed test roles and business rules; no real student information; security and privacy review arranged. This plan is not a record of tests performed.

| ID | Requirement | Scenario | Expected result | Status |
| --- | --- | --- | --- | --- |
| UAT-01 | BA-01 | Submit a valid categorized request. | Unique reference, open status, due date and creation audit entry are recorded. | Not executed |
| UAT-02 | BA-01 | Submit with required fields missing or invalid category/priority. | Clear validation message; no ticket is created. | Not executed |
| UAT-03 | BA-02 | Filter by priority, category and active status. | Only matching tickets appear; no-match filter shows an empty result. | Not executed |
| UAT-04 | BA-03 | Assign a ticket to an authorized officer. | Assignee, activity entry and applicable notifications reflect the assignment. | Not executed |
| UAT-05 | BA-04 | Move ticket to pending student and provide a reason. | Status and reason are recorded, with permitted user visibility. | Not executed |
| UAT-06 | BA-04 | Resolve first without a note, then with a valid note. | Missing note is rejected; valid resolution records note, timestamp and status. | Not executed |
| UAT-07 | BA-05 | Admin updates a valid SLA matrix; try invalid values and unauthorized change. | Valid update succeeds; invalid and unauthorized changes are rejected. | Not executed |
| UAT-08 | BA-06 | Load the [synthetic fixture](../sample-data/tickets.csv) at its fixed cutoff. | Metrics match the [KPI expected results](kpi-dictionary.md). | Not executed |
| UAT-09 | BA-06 | Check age at 24, 72 and 168 h, and due-date equality. | Exactly one age band applies; due date equal to cutoff is not overdue. | Not executed |
| UAT-10 | BA-07 | Check role-specific access using different synthetic student accounts. | No unauthorized reads, edits or internal-note exposure. | Not executed |
| UAT-11 | BA-08 | Escalate a request using authorized role and reason. | Escalation is recorded and visible to appropriate roles; SLA reporting follows agreed definition. | Not executed |

## Proposed exit criteria

- Every Must requirement has an agreed acceptance test and traceable outcome.
- All high-severity defects, privacy and authorization concerns are resolved.
- KPI totals reconcile with a known independent synthetic fixture, including timestamp and age boundaries.
- Designated institutional stakeholders approve the workflow, reporting definitions and remaining risks.

Record actual results, evidence, reviewer and date only after execution. No implementation or production readiness is claimed by this case study.
