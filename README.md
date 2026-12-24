# EduDesk | Student Support Ticket Management

**Business Analysis · Service Operations · SLA & KPI Reporting**

EduDesk is a portfolio case study of a student service management system that centralizes administrative requests, assigns accountability, and gives staff visibility into ageing and overdue work.

> **Scope:** Business analysis of an existing development prototype, not a production deployment. Requirements, test scenarios and reporting refinements are proposed deliverables. No stakeholder interviews, production metrics or executed application UAT are claimed.

## Business challenge

Students need one clear place to ask for help with fees, attendance, identity cards and certificates. Staff need a prioritized queue, and administrators need consistent service targets and workload reporting.

| Stakeholder | Business need | Proposed success measure |
| --- | --- | --- |
| Student | Submit and track requests | Clear status and meaningful updates |
| Staff | Prioritize, own and resolve work | Open backlog and workload by assignee |
| Administrator | Manage service commitments | Overdue backlog and resolution-time reporting |

## Proposed operating workflow

```mermaid
flowchart TD
  A[Student submits request] --> B[Open ticket and calculate due date]
  B --> C[Assign staff / owner]
  C --> D[In progress]
  D --> E{Need additional information?}
  E -->|Internal action| F[Pending]
  E -->|Student action| G[Pending student]
  F --> D
  G --> D
  E -->|No| H[Resolve with notes]
  H --> I[Closed]
  B -. SLA risk .-> J[Escalated]
  D -. SLA risk .-> J
  J --> D
```

This is the proposed operating model, aligned with documented statuses. It is not an assertion that every transition is enforced by the prototype.

## Portfolio deliverables

| Deliverable | What it covers |
| --- | --- |
| [Business requirements & traceability](docs/requirements.md) | Stakeholders, scope, prioritized user stories, acceptance criteria and source evidence |
| [KPI dictionary & worked example](docs/kpi-dictionary.md) | Backlog, ageing, resolution time, workload and proposed SLA adherence |
| [UAT plan](docs/uat-plan.md) | Functional, reporting, access-control and boundary-value scenarios |
| [Synthetic ticket data](sample-data/tickets.csv) | Eight fictional, non-personal records for reconciling example metrics |

## Existing implementation context

- **React + Vite** frontend with student, staff and administrator workflows.
- **Node.js + Express** service layer with **SQLite** persistence.
- Documented ticket categories, assignment and ownership, priority-based service commitments, status transitions and activity history.
- Reporting route includes workload, overdue, resolution time and ageing measures.

[Original implementation (DINO-XO/HR)](https://github.com/DINO-XO/HR) · [Ticket logic](https://github.com/DINO-XO/HR/blob/main/server/routes/tickets.js) · [Statistics logic](https://github.com/DINO-XO/HR/blob/main/server/routes/stats.js) · [SLA configuration](https://github.com/DINO-XO/HR/blob/main/server/routes/sla.js)

The original implementation remains in the earlier portfolio; this repository is intentionally a standalone BA documentation project. The technical evidence was reviewed, but the application was not run or security-tested for this case study.

## Recommended next steps

Confirm the operating and reporting definitions with stakeholders, review privacy and role-based access, and execute the UAT plan against a synthetic dataset before considering real deployment.
