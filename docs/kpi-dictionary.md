# KPI dictionary & reporting example

[← Project overview](../README.md)

## Metric definitions

Source evidence: [existing statistics route](https://github.com/DINO-XO/HR/blob/main/server/routes/stats.js).

| Metric | Definition | Operational purpose |
| --- | --- | --- |
| Total requests | Count of all tickets in selected reporting population | Demand volume |
| Outstanding backlog | Count with status other than resolved or closed | Work remaining |
| Overdue backlog | Outstanding tickets whose due date is earlier than the reporting cutoff | Urgent follow-up |
| Flagged SLA breaches | Count of records with the breach flag set | Identify records marked for SLA review |
| Mean resolution time | Mean elapsed hours from creation to recorded resolution, among resolved records with timestamps | Service delivery performance |
| Ageing | Outstanding work grouped into mutually exclusive elapsed-hour bands | Find stale work |
| Staff workload | Outstanding assigned tickets grouped by officer; show unassigned work separately | Balance capacity |
| Category mix | Count of requests grouped by category | Understand recurring needs |
| On-time resolution rate (proposed) | Resolved records with resolution time at or before due date ÷ eligible resolved records with known due date × 100 | Measure completed work against targets |

### Interpretation rules

This is a suggested reporting contract. Use a consistent UTC reporting cutoff, exclude records created after it, and define the population before publishing trends. Age bands are **0–<24 h**, **24–<72 h**, **72–168 h inclusive**, and **>168 h**. Each outstanding ticket belongs to exactly one band. Mark ratios as not applicable when the denominator is zero. Closed records with a recorded resolution timestamp may contribute to resolution metrics.

The prototype has a stored SLA flag. That flag should not automatically be interpreted as the inverse of on-time resolution: manual escalation and service timing need separate definitions. Its existing age-bucket and overdue logic also warrant boundary and timestamp reconciliation. The on-time measure below is a proposal, not a claim that the original API implements it.

## Worked example: synthetic data

[Download/open the fictional eight-ticket fixture](../sample-data/tickets.csv). No real people, emails, student identifiers or service records appear in it.

**Reporting cutoff:** 2026-12-24 12:00 UTC. The example uses elapsed calendar hours and fixed due dates.

| Metric | Expected example result |
| --- | ---: |
| Total requests | 8 |
| Outstanding backlog | 5 |
| Overdue backlog | 2 |
| Flagged SLA breaches | 3 |
| Mean resolution time | 15.3 hours |
| On-time resolution rate | 2 / 3 = 66.7% |

### Ageing distribution

| Age interval | Outstanding count |
| --- | ---: |
| 0–<24 h | 2 |
| 24–<72 h | 1 |
| 72–168 h | 1 |
| >168 h | 1 |
| **Total** | **5** |

### Workload reconciliation

| Assignee | Outstanding count |
| --- | ---: |
| Staff A | 2 |
| Staff B | 2 |
| Unassigned | 1 |
| **Total** | **5** |

The due date exactly at the cutoff is not past due. A resolution exactly at its deadline counts as on time. The three resolved durations are 4 h, 12 h and 30 h; (4 + 12 + 30) ÷ 3 = 15.3 h rounded.

**Evidence boundary:** These values are calculated from the illustrative CSV, not obtained from a production dashboard. Application UAT remains unexecuted.
