# SAP Digital Manufacturing MDO Knowledge Base

> **20 manufacturing intelligence reports built on live SAP DM data.** Real SQL, real HANA queries, real findings -- no synthetic data, no estimates. Every number in this repo came from an actual MDO view.

[![20 Reports](https://img.shields.io/badge/Reports-20-blue)](reports/)
[![MDO Views](https://img.shields.io/badge/MDO%20Views-58-green)](docs/MDO_VIEWS_REFERENCE.md)
[![Plants](https://img.shields.io/badge/Plants-D100%20%2B%20P110-orange)](docs/ARCHITECTURE.md)
[![PDF Examples](https://img.shields.io/badge/PDF%20Examples-21-red)](reports/pdf/)

## Why This Exists

SAP Digital Manufacturing exposes all shop floor data through **58 pre-built HANA views** called Manufacturing Data Objects (MDOs). The problem: there is almost no public documentation showing what you can actually build with them.

This knowledge base fills that gap. It contains:
- **20 complete manufacturing reports** covering OEE, traceability, quality, labor, scheduling, compliance, and tooling
- **Full SQL for every query** -- copy, adapt, and run
- **Documented gotchas** that will save you hours (NVARCHAR numerics, missing IS_DELETED columns, wrong column names)
- **PDF exports** of every report -- formatted examples showing what the output looks like
- **Cross-report findings** that only appear when you combine data across multiple MDO views

---

## See What the Reports Look Like

Before you read the table, here is what an actual report looks like. These are real outputs from live SAP DM queries.

### R01 - OEE Deep-Dive by Resource and Shift (Plant D100)

![R01 OEE Report -- KPI tiles and resource availability table](assets/screenshots/r01-preview-1.png)

**What you see above:** KPI headline tiles (358,591 OEE periods analyzed; C_OVEN accumulating 1,120 days of downtime; BR-PAINT001 at 2.38% worst quality rate; Night shift with 30% fewer downtime incidents), followed by the resource availability ranking table sorted worst-first. Every cell is a live SQL result.

---

### R10 - First Pass Yield and Scrap Analysis (Plants D100 + P110)

![R10 FPY Report -- operation yield and scrap trend table](assets/screenshots/r10-preview-1.png)

**What you see above:** Fleet-level FPY headline (99.98% across all operations), Brake product FPY (95.94%), total scrapped units (1,000), and rework FPY (83.19%). Below: per-operation FPY table, material scrap ranking, and monthly scrap trend. The D100 vs P110 quality gap is immediately visible.

---

### R19 - Worker Certification Compliance and Expiry (Plants D100 + P110)

![R19 Certification Report -- expired certifications with cross-reference to labor hours](assets/screenshots/r19-preview-1.png)

**What you see above:** A 33% non-compliance rate, two valve assemblers with expired certifications for 383 and 922 days -- and the kicker: cross-referencing TIME_LOG_V confirms they logged 2,131 combined labor hours in that expired state. This is the kind of finding that only surfaces when you join MDO views together.

---

> **All 20 reports follow this same format.** Check the [`reports/`](reports/) folder for every spec, and [`reports/pdf/`](reports/pdf/) for formatted PDF exports you can share immediately.

---

## The 20 Reports at a Glance

Each ID links to the full report spec (SQL queries, methodology, results tables, findings, and recommendations). The PDF column links to a formatted export you can share with stakeholders today.

| ID | Title | Domain | Plants | Key KPIs | PDF |
|---|---|---|---|---|---|
| [R01](reports/R01%20-%20OEE%20Deep-Dive%20by%20Resource%20and%20Shift.md) | OEE Deep-Dive by Resource and Shift | OEE | D100 | Availability, Performance, Quality, OEE | [PDF](reports/pdf/R01%20-%20OEE%20Deep-Dive%20by%20Resource%20and%20Shift.pdf) |
| [R02](reports/R02%20-%20OEE%20Six%20Big%20Losses%20and%20Loss%20Reasons.md) | OEE Six Big Losses and Loss Reasons | OEE | P110 | Six Big Losses, Loss Category Split | [PDF](reports/pdf/R02%20-%20OEE%20Six%20Big%20Losses%20and%20Loss%20Reasons.pdf) |
| [R03](reports/R03%20-%20MTBF%20and%20MTTR%20Equipment%20Reliability.md) | MTBF and MTTR Equipment Reliability | Reliability | D100, P110 | MTBF, MTTR, Failure Count | [PDF](reports/pdf/R03%20-%20MTBF%20and%20MTTR%20Equipment%20Reliability.pdf) |
| [R04](reports/R04%20-%20Downtime%20Pareto%20and%20Top%20Loss%20Reasons.md) | Downtime Pareto and Top Loss Reasons | OEE | D100, P110 | Downtime Pareto, Planned vs Unplanned | [PDF](reports/pdf/R04%20-%20Downtime%20Pareto%20and%20Top%20Loss%20Reasons.pdf) |
| [R05](reports/R05%20-%20As-Built%20Device%20History%20Record.md) | As-Built Device History Record | Traceability | D100 | As-Built Completeness, DHR | [PDF](reports/pdf/R05%20-%20As-Built%20Device%20History%20Record.pdf) |
| [R06](reports/R06%20-%20Component%20Genealogy%20and%20Where-Used%20Trace.md) | Component Genealogy and Where-Used Trace | Traceability | D100 | Genealogy Coverage, Assembly Depth | [PDF](reports/pdf/R06%20-%20Component%20Genealogy%20and%20Where-Used%20Trace.pdf) |
| [R07](reports/R07%20-%20Serial%20Batch%20Traceability%20and%20Recall%20Readiness.md) | Serial Batch Traceability and Recall Readiness | Traceability | D100, P110 | Traceability Coverage, Recall Scope | [PDF](reports/pdf/R07%20-%20Serial%20Batch%20Traceability%20and%20Recall%20Readiness.pdf) |
| [R08](reports/R08%20-%20Process%20Order%20Genealogy%20and%20Batch%20Record.md) | Process Order Genealogy and Batch Record | Traceability | P110 | Batch Record Completeness, Genealogy | [PDF](reports/pdf/R08%20-%20Process%20Order%20Genealogy%20and%20Batch%20Record.pdf) |
| [R09](reports/R09%20-%20Nonconformance%20Pareto%20and%20Defect%20Analysis.md) | Nonconformance Pareto and Defect Analysis | Quality | D100, P110 | NC Rate, Defect Pareto (top 5) | [PDF](reports/pdf/R09%20-%20Nonconformance%20Pareto%20and%20Defect%20Analysis.pdf) |
| [R10](reports/R10%20-%20First%20Pass%20Yield%20and%20Scrap%20Analysis.md) | First Pass Yield and Scrap Analysis | FPY | D100, P110 | FPY, Scrap Rate per Operation | [PDF](reports/pdf/R10%20-%20First%20Pass%20Yield%20and%20Scrap%20Analysis.pdf) |
| [R11](reports/R11%20-%20Rework%20and%20Disposition%20Flow.md) | Rework and Disposition Flow | Rework | D100, P110 | Rework Rate, Disposition Cycle Time | [PDF](reports/pdf/R11%20-%20Rework%20and%20Disposition%20Flow.pdf) |
| [R12](reports/R12%20-%20SPC%20Data%20Collection%20Conformance.md) | SPC Data Collection Conformance | Quality Systems | D100, P110 | Collection Rate, Out-of-Spec % | [PDF](reports/pdf/R12%20-%20SPC%20Data%20Collection%20Conformance.pdf) |
| [R13](reports/R13%20-%20Buyoff%20and%20Electronic%20Signature%20Compliance.md) | Buyoff and Electronic Signature Compliance | Compliance | D100, P110 | Signature Coverage Rate, Unsigned SFC % | [PDF](reports/pdf/R13%20-%20Buyoff%20and%20Electronic%20Signature%20Compliance.pdf) |
| [R14](reports/R14%20-%20Order%20Execution%20Status%20and%20WIP%20Aging.md) | Order Execution Status and WIP Aging | Scheduling | D100, P110 | WIP Aging, Stuck Orders % | [PDF](reports/pdf/R14%20-%20Order%20Execution%20Status%20and%20WIP%20Aging.pdf) |
| [R15](reports/R15%20-%20Schedule%20Adherence%20and%20On-Time%20Completion.md) | Schedule Adherence and On-Time Completion | Scheduling | D100 | OTD, Schedule Variance | [PDF](reports/pdf/R15%20-%20Schedule%20Adherence%20and%20On-Time%20Completion.pdf) |
| [R16](reports/R16%20-%20Cycle%20Time%20and%20Throughput%20by%20Operation.md) | Cycle Time and Throughput by Operation | Throughput | D100, P110 | Cycle Time, Takt Time, P90 | [PDF](reports/pdf/R16%20-%20Cycle%20Time%20and%20Throughput%20by%20Operation.pdf) |
| [R17](reports/R17%20-%20Production%20Yield%20by%20Material%20and%20Product%20Mix.md) | Production Yield by Material and Product Mix | Yield | D100, P110 | Yield Rate, Material Scrap Rate | [PDF](reports/pdf/R17%20-%20Production%20Yield%20by%20Material%20and%20Product%20Mix.pdf) |
| [R18](reports/R18%20-%20Labor%20Efficiency%20and%20Utilization.md) | Labor Efficiency and Utilization | Labor | D100 | Labor Capture Rate, Hours per Order | [PDF](reports/pdf/R18%20-%20Labor%20Efficiency%20and%20Utilization.pdf) |
| [R19](reports/R19%20-%20Worker%20Certification%20Compliance%20and%20Expiry.md) | Worker Certification Compliance and Expiry | Compliance | D100, P110 | Compliance Rate, Days Expired | [PDF](reports/pdf/R19%20-%20Worker%20Certification%20Compliance%20and%20Expiry.pdf) |
| [R20](reports/R20%20-%20Tool%20Life%20and%20Usage%20Monitoring.md) | Tool Life and Usage Monitoring | Tooling | D100 | Tool Utilization, PM Risk Score | [PDF](reports/pdf/R20%20-%20Tool%20Life%20and%20Usage%20Monitoring.pdf) |

**Explore the full specs:** [reports/](reports/) | **Download all PDFs:** [reports/pdf/](reports/pdf/)

---

## What Each Report Contains

Every report in `reports/` follows the same structure:

- **Executive summary** -- bullet points with the actual numbers, written to be copy-pasteable into a management deck
- **Business questions answered** -- the specific manufacturing decisions this report informs
- **Data sources and joins** -- which MDO views, which columns, which join keys
- **Method and KPI definitions** -- formulas and caveats (e.g. when Performance > 100% and why)
- **Full SQL** -- multiple query blocks, copy-and-run ready, with your schema placeholder
- **Results** -- rendered data tables from the actual queries
- **Findings and recommendations** -- numbered action items tied directly to the data
- **Related reports** -- cross-links to reports that complement or explain this one

---

## Cross-Report Findings

Three high-impact patterns emerged that cannot be seen from any single report alone.

### Finding A: Valve Assembly Multi-Dimensional Risk

D100's VALVE ASSEMBLY operation simultaneously holds negative records across **five independent reports**:

| Dimension | Report | Finding |
|---|---|---|
| Quality | R09, R10, R17 | Highest scrap rate (32%), lowest FPY (68%) |
| Delivery | R15 | Lowest OTD (35.5%) -- 2 of 3 orders late |
| Labor | R18 | Only 7.1% labor capture; 8-worker team |
| Certifications | R19 | 100% of valve assemblers have expired certifications |
| Tooling | R20 | 5,420 combined tool-hours; 3 of 4 tools manual-tracked |

This is not five separate problems. It is one operation that is under-resourced, under-measured, and under-managed.

### Finding B: SAP DM Adoption Gap (D100)

Multiple independent signals indicate SAP DM is in early-adoption phase at D100:

| Signal | Report | Evidence |
|---|---|---|
| Labor not logged | R18 | ~5% labor capture rate across the plant |
| DC checkpoints skipped | R12 | Below 50% collection rate at most work centers |
| Buyoffs incomplete | R13 | Partial signature coverage |
| Certifications not enforced | R19 | 922-day overdue certificate persisting undetected |

This pattern means KPIs derived from SAP DM data under-represent true operational performance. Improving adoption reveals the real baseline before it improves performance.

### Finding C: P110 Process Plant vs D100 Quality Gap

P110 (Process Industry batch operations) outperforms D100 (Discrete assembly) across all quality dimensions:

| Metric | P110 | D100 | Gap |
|---|---|---|---|
| Yield | 92.8% | 71.4% | +21.4 pp |
| NC Rate | Lower | Higher | P110 favored |
| Cert Compliance | Higher | 66.7% | P110 favored |

---

## Quick Start

### Prerequisites

1. **SAP DM tenant** with MDO views enabled
2. **HANA access** to your MDO schema (format: `USR_<tenant-id>`)
3. **SQL client** or the DM_ICDI20_MDO MCP server (see [Architecture](docs/ARCHITECTURE.md))

### Find your schema and run your first query

```sql
-- Step 1: Find your MDO schema name
SELECT SCHEMA_NAME FROM SYS.SCHEMAS WHERE SCHEMA_NAME LIKE 'USR_%';

-- Step 2: Confirm 58 MDO views are present
SELECT COUNT(*) AS MDO_VIEW_COUNT
FROM SYS.VIEWS
WHERE SCHEMA_NAME = '<YOUR_SCHEMA>'
  AND VIEW_NAME LIKE 'SAP_MDO_%';
-- Should return 58

-- Step 3: Count active SFCs (Shop Floor Controls) in your plant
SELECT STATUS, COUNT(*) AS CNT
FROM "<YOUR_SCHEMA>"."SAP_MDO_SFC_V"
WHERE PLANT = 'D100'
GROUP BY STATUS
ORDER BY CNT DESC;
```

### Key gotchas before you start

| # | Issue | Rule |
|---|---|---|
| G1 | Numeric fields stored as NVARCHAR | Always `CAST(col AS DECIMAL(18,4))` before math |
| G2 | QUANTITY in NON_CONFORMANCE_V | Native DECIMAL -- no cast needed |
| G3 | DC_PARAMETER_VALUE can contain text ('YES'/'NO') | Never blindly cast -- check type first |
| G4 | Soft-deleted records in 6+ views | Add `WHERE IS_DELETED='false'` to DOWNTIME_V, SFC_ASSEMBLY_V, DATA_COLLECTION_V, ORDER_SCHEDULE_V, TIME_LOG_V, USER_CERTIFICATION_ASSIGNMENT_V |
| G5 | TOOL_USAGE_LOG_V time unit | USAGE_TIME is in **minutes** (divide by 60 for hours) |
| G6 | TIME_LOG_V column name | Use `WORK_CENTER` (not `WORKCENTER`) |
| G7 | ORDER_V quantity column | Use `QUANTITY_GR` (not `ACTUAL_GR_QTY`) |
| G8 | SFC_HIERARCHY_V | Has no PLANT column AND no IS_DELETED column |
| G9 | OEE_V / SFC_STEP_STATUS_V / SFC_V | No IS_DELETED column -- do NOT add it |

See [SQL Cookbook](docs/SQL_COOKBOOK.md) for the full list with examples.

---

## Repository Structure

```
.
├── README.md
├── docs/
│   ├── ARCHITECTURE.md          -- SAP DM architecture, MDO concept, data flow
│   ├── KPI_DEFINITIONS.md       -- OEE, MTBF, MTTR, FPY, OTD, and all KPIs with formulas
│   ├── MDO_VIEWS_REFERENCE.md   -- All 58 MDO views with schema notes and gotchas
│   └── SQL_COOKBOOK.md          -- Reusable query patterns and gotcha index
├── reports/
│   ├── INDEX.md                 -- All 20 reports: descriptions and cross-links
│   ├── R01 - OEE Deep-Dive by Resource and Shift.md
│   ├── R02 - OEE Six Big Losses and Loss Reasons.md
│   ├── R03 - MTBF and MTTR Equipment Reliability.md
│   ├── R04 - Downtime Pareto and Top Loss Reasons.md
│   ├── R05 - As-Built Device History Record.md
│   ├── R06 - Component Genealogy and Where-Used Trace.md
│   ├── R07 - Serial Batch Traceability and Recall Readiness.md
│   ├── R08 - Process Order Genealogy and Batch Record.md
│   ├── R09 - Nonconformance Pareto and Defect Analysis.md
│   ├── R10 - First Pass Yield and Scrap Analysis.md
│   ├── R11 - Rework and Disposition Flow.md
│   ├── R12 - SPC Data Collection Conformance.md
│   ├── R13 - Buyoff and Electronic Signature Compliance.md
│   ├── R14 - Order Execution Status and WIP Aging.md
│   ├── R15 - Schedule Adherence and On-Time Completion.md
│   ├── R16 - Cycle Time and Throughput by Operation.md
│   ├── R17 - Production Yield by Material and Product Mix.md
│   ├── R18 - Labor Efficiency and Utilization.md
│   ├── R19 - Worker Certification Compliance and Expiry.md
│   ├── R20 - Tool Life and Usage Monitoring.md
│   └── pdf/
│       ├── R00 - Reports Index.pdf
│       ├── R01 - OEE Deep-Dive by Resource and Shift.pdf
│       └── ... (21 PDFs total, R00-R20)
├── assets/
│   └── screenshots/             -- Report preview images used in this README
└── sql/
    ├── oee/
    ├── quality/
    ├── traceability/
    ├── scheduling/
    └── labor_tooling/
```

---

## Technical Environment

| Component | Detail |
|---|---|
| Platform | SAP BTP (Business Technology Platform) |
| Application | SAP Digital Manufacturing (SAP DM) |
| Database | SAP HANA Cloud |
| MDO Schema | `USR_<tenant-id>` (58 SAP_MDO_*_V views) |
| MCP Server | DM_ICDI20_MDO (token-refresh stdio proxy) |
| Query tool | SAP HANA SQL console or any JDBC/ODBC client |
| Plants used | D100 (Discrete: assembly, valve, brake) + P110 (Process: filling, bottling) |

---

## License

This knowledge base and all SQL queries are provided for educational and reference purposes. The underlying SAP DM product and MDO view definitions are proprietary to SAP SE.

---

*Generated 2026-12-10 | SAP Digital Manufacturing MDO Knowledge Base | Plants D100 + P110*
