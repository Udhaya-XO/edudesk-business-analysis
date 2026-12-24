# Business requirements & traceability

 [← Project overview](../README.md)

## 1. Scope and stakeholders

**In scope:** student service-request intake, classification, ownership, assignment, priority, due-date tracking, pending reasons, resolution notes, escalation, audit trail and management reporting.

**Out of scope for this case study:** live student records, integration with a real college system, finance processing, production hosting and a completed compliance or security assessment.

| Stakeholder | Responsibility |
| --- | --- |
| Student | Submit a request, provide additional information and view permitted updates |
| Staff officer | Triage, accept ownership, update status and record resolution |
| Administrator | Maintain service targets, review escalations and balance operational workload |
| Institutional data owner | Confirm privacy, retention and access rules before any live use |

## 2. Priority service targets

The earlier project's documented SLA matrix is shown below. These are configurable prototype defaults, not confirmed commitments made by a real institution.

| Priority | First response | Resolution | Escalation threshold |
| --- | ---: | ---: | ---: |
| Critical | 1 h | 4 h | 2 h |
| High | 4 h | 24 h | 8 h |
| Medium | 8 h | 72 h | 24 h |
| Low | 24 h | 168 h | 48 h |

Confirm whether the clock runs in calendar or business hours; whether student holds pause it; and whether a change in priority recalculates the deadline from creation or change time.

## 3. Proposed requirements and acceptance criteria

MoSCoW priority is an analyst recommendation, not a stakeholder-approved prioritization.

| ID | Priority | User story / requirement | Acceptance criteria | UAT |
| --- | --- | --- | --- | --- |
| BA-01 | Must | As a student, create a categorized request. | Valid request receives unique reference, open status and due date; incomplete requests are rejected. | UAT-01, 02 |
| BA-02 | Must | As a staff member, view and filter outstanding tickets. | Filters return only matching categories and priorities; empty results are clearly presented. | UAT-03 |
| BA-03 | Must | As a staff member, assign a ticket to an accountable officer. | Assignment appears in the ticket record and appropriate activity history; authorized parties are notified. | UAT-04 |
| BA-04 | Must | As a staff member, record a pending reason and resolve a request. | Pending reason is recorded; resolution note and timestamp are required; valid status is visible to permitted users. | UAT-05, 06 |
| BA-05 | Must | As an administrator, configure priority-based service targets. | Only authorized administrators may edit; targets must be valid positive values with logically consistent thresholds. | UAT-07 |
| BA-06 | Must | As an administrator, reconcile management reporting. | Total requests, backlog, overdue counts and ageing bands match the source data at the same cutoff. | UAT-08, 09 |
| BA-07 | Must | As a student, access only my permitted ticket data. | Unauthorized reads and changes are blocked; internal notes are not disclosed to unauthorized roles. | UAT-10 |
| BA-08 | Should | As an officer, escalate a ticket requiring urgent attention. | Escalation reason, status and notifications are recorded; escalation and SLA breach are reported distinctly. | UAT-11 |

## 4. Requirements-to-evidence traceability

| Requirement | Relevant original prototype source | Review status |
| --- | --- | --- |
| BA-01–04 | [Ticket routes](https://github.com/DINO-XO/HR/blob/main/server/routes/tickets.js) | Static source reviewed; requirements still require UAT |
| BA-05 | [SLA configuration route](https://github.com/DINO-XO/HR/blob/main/server/routes/sla.js) | Static source reviewed; validation policy needs confirmation |
| BA-06 | [Statistics route](https://github.com/DINO-XO/HR/blob/main/server/routes/stats.js) | Static source reviewed; reporting definitions need reconciliation |
| BA-07 | [Ticket routes](https://github.com/DINO-XO/HR/blob/main/server/routes/tickets.js) | Full authorization/privacy assurance not established |
| BA-08 | [Ticket route escalation logic](https://github.com/DINO-XO/HR/blob/main/server/routes/tickets.js) | Static source reviewed; distinction between escalation and breach needs agreement |

## 5. Decisions to close before UAT

- Confirm role permissions, internal note visibility and audit retention with the institutional data owner.
- Agree how the ticket owner differs from the assigned officer; define who may close or reopen a ticket.
- Define the service clock, priority-change treatment, escalation rules and SLA denominators.
- Confirm reporting timestamps, timezone, ageing boundaries and historical snapshot policy.

These are proposed requirements based on the earlier development prototype. They are not the output of live stakeholder workshops or signed-off requirements.
