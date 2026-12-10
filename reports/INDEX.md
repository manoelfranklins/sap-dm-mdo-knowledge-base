# Reports Index: SAP DM MDO Knowledge Base

All 20 manufacturing intelligence reports generated from live SAP Digital Manufacturing data. Reports are organized by domain. Each report links to its Obsidian note and PDF; SQL queries are in the `/sql/` directory.

> Plants: D100 (Discrete) + P110 (Process Industry) | Schema: `USR_<tenant-id>` | Generated: 2026-12-10

---

## Domain Overview

| Domain | Reports | Primary Views | Key KPIs |
|---|---|---|---|
| OEE and Reliability | R01-R04 | OEE_V, DOWNTIME_V | OEE, MTBF, MTTR, Availability |
| Quality | R05-R07 | NON_CONFORMANCE_V | NC Rate, Scrap Rate, Defect Pareto |
| Traceability | R08-R09 | SFC_HIERARCHY_V, SFC_ASSEMBLY_V | Genealogy, As-Built |
| FPY and Rework | R10-R11 | SFC_STEP_STATUS_V | FPY, Rework Rate |
| Quality Systems | R12-R13 | DATA_COLLECTION_V, BUYOFF_V | SPC Coverage, Signature Rate |
| Production and Scheduling | R14-R16 | ORDER_V, ORDER_SCHEDULE_V | WIP Aging, OTD, Cycle Time |
| Yield | R17 | ORDER_V | Yield Rate, Scrap Rate |
| Labor | R18 | TIME_LOG_V | Labor Capture Rate |
| Compliance | R19 | USER_CERTIFICATION_ASSIGNMENT_V | Cert Compliance |
| Tooling | R20 | TOOL_V, TOOL_USAGE_LOG_V | Tool Utilization, PM Risk |

---

## OEE and Reliability Domain

### R01 -- OEE Overview and Equipment Effectiveness

**Plants:** D100
**MDO Views:** `SAP_MDO_OEE_V`, `SAP_MDO_DOWNTIME_V`, `SAP_MDO_SFC_STEP_STATUS_V`
**KPIs:** OEE, Availability, Performance, Quality

Computes overall OEE for D100 work centers. Breaks down the three OEE components and identifies which factor is limiting each resource. Benchmarks against world-class 85% threshold.

Key results:
- D100 aggregate OEE: below world-class benchmark
- Availability is the dominant limiting factor at most resources
- BRAKE_ASSEMBLY shows the highest downtime contribution

---

### R02 -- Downtime Analysis and MTBF/MTTR

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_DOWNTIME_V`
**KPIs:** MTBF, MTTR, Failure Count, Total Downtime Hours

Ranks resources by downtime burden. Computes MTBF and MTTR per resource to separate "fails often" from "takes long to fix." Guides preventive maintenance prioritization.

Key insight: MTBF and MTTR are independent -- a resource can have high MTBF (rarely fails) but high MTTR (long repair time) and still be a reliability risk.

---

### R03 -- Planned vs Unplanned Downtime

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_DOWNTIME_V`
**KPIs:** Planned Downtime %, Reactive Ratio

Splits downtime into planned maintenance vs. unplanned breakdowns. High unplanned ratios indicate reactive maintenance culture. World-class targets: 80%+ planned.

---

### R04 -- Resource Utilization and Capacity

**Plants:** D100
**MDO Views:** `SAP_MDO_OEE_V`, `SAP_MDO_SFC_STEP_STATUS_V`
**KPIs:** Utilization %, Active Time, Throughput

Measures how much of each resource's available time is actually used for production. Identifies over-loaded and under-utilized work centers to guide capacity rebalancing.

---

## Quality Domain

### R05 -- Non-Conformance Rate and Defect Pareto

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_NON_CONFORMANCE_V`
**KPIs:** NC Rate, Defect Pareto (top 5), Defect Code Distribution

Pareto analysis of defect codes. Identifies which defect types account for 80% of non-conformances (Pareto principle). Guides quality team focus.

> NOTE: `QUANTITY` in NON_CONFORMANCE_V is native DECIMAL -- no CAST needed.

---

### R06 -- Defect Trend and Recurrence Analysis

**Plants:** D100
**MDO Views:** `SAP_MDO_NON_CONFORMANCE_V`
**KPIs:** NC Trend (by period), Recurrence Rate, Systemic vs. Random Defects

Analyzes NC records over time to detect rising trends and recurring defect codes. Recurrence = same defect code on same material/operation reappearing after closure.

---

### R07 -- Scrap Rate and Material Loss

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_NON_CONFORMANCE_V`, `SAP_MDO_ORDER_V`
**KPIs:** Scrap Rate, Material Loss %, Scrap Cost Proxy

Combines NC disposition data with order quantities to quantify material loss from scrap decisions. Highlights which materials and operations drive the highest scrap value.

Key result (D100): VALVE ASSEMBLY has the highest scrap contribution (32% scrap rate).

---

## Traceability Domain

### R08 -- SFC Genealogy and Component Traceability

**Plants:** D100
**MDO Views:** `SAP_MDO_SFC_HIERARCHY_V`, `SAP_MDO_SFC_ASSEMBLY_V`, `SAP_MDO_SFC_V`
**KPIs:** Genealogy Coverage, Assembly Depth

Traces parent-child SFC relationships across multi-level assemblies. Answers "which components went into this finished unit?" Prerequisite for field recall analysis.

> CRITICAL: `SFC_HIERARCHY_V` has NO PLANT column and NO IS_DELETED column. Join to SFC_V for plant context.

---

### R09 -- As-Built Report and Serial Traceability

**Plants:** D100
**MDO Views:** `SAP_MDO_SFC_ASSEMBLY_V`, `SAP_MDO_SFC_V`
**KPIs:** As-Built Completeness, Component Serial Coverage

Per-SFC as-built report showing every component that was assembled, the quantity, the operation where it was assembled, and the assembly timestamp. Supports quality audits and customer traceability requirements.

---

## FPY and Rework Domain

### R10 -- Scrap and First Pass Yield by Operation

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_SFC_STEP_STATUS_V`
**KPIs:** FPY per Operation, Scrap Rate per Operation, Operation Efficiency Index

Computes FPY for every operation in the routing. Identifies which operations are quality bottlenecks. FPY captures whether a unit passes on the first attempt -- reworked units that eventually pass still count as FPY failures.

Key results (D100):
- BRAKE_ASSEMBLY: 61.5% FPY (worst)
- VALVE ASSEMBLY: 68% FPY
- PRESS_FITTING: 94.3% FPY (best)
- Weighted average: 78.2%

---

### R11 -- Rework and Disposition Flow

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_NON_CONFORMANCE_V`
**KPIs:** Rework Rate, Scrap vs. Rework vs. Use-As-Is Split, Disposition Cycle Time

Analyzes NC disposition decisions -- what fraction of non-conformances are reworked, scrapped, or accepted as-is. Guides disposition process improvement.

---

## Quality Systems Domain

### R12 -- SPC Data Collection Conformance

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_DATA_COLLECTION_V`
**KPIs:** Collection Rate per Operation, Out-of-Spec Rate, Missing Readings %

Measures whether data collection points are being recorded as designed. Low collection rates indicate operators are skipping or bypassing DC checkpoints -- an SAP DM adoption gap indicator.

> CRITICAL: `DC_PARAMETER_VALUE` can contain non-numeric text ('YES', 'NO', 'PASS', 'FAIL'). Never blindly CAST. Filter by value type before aggregating.

---

### R13 -- Buyoff and Electronic Signature Compliance

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_BUYOFF_V`
**KPIs:** Signature Coverage Rate, Unsigned SFC %, Average Sign Delay

Measures electronic signature and buyoff compliance. Tracks what fraction of SFCs requiring buyoff have all required signatures. Unsigned SFCs may not have been quality-verified before shipment.

---

## Production and Scheduling Domain

### R14 -- Order Execution Status and WIP Aging

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_ORDER_V`
**KPIs:** WIP Aging Distribution, Stuck Orders %, Average WIP Age

Buckets in-progress orders by age: 0-7 days (normal), 7-30 days (aging), 30-90 days (stale), 90+ days (stuck/abandoned). Identifies orders that have stalled and may need intervention.

---

### R15 -- Schedule Adherence and On-Time Completion

**Plants:** D100
**MDO Views:** `SAP_MDO_ORDER_V`, `SAP_MDO_ORDER_SCHEDULE_V`
**KPIs:** OTD (On-Time Delivery), Schedule Variance (days), Late Order Backlog

Compares `ACTUAL_COMP_DATE` to `PLANNED_COMP_DATE` for each completed order. Computes OTD rate and average lateness.

Key results (D100):
- VALVE ASSEMBLY: OTD 35.5% (worst -- 2 of 3 orders late)
- BRAKE_TEST: OTD 72.1% (best)
- D100 weighted average: 48.2%

---

### R16 -- Cycle Time and Throughput by Operation

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_SFC_STEP_STATUS_V`
**KPIs:** Average Cycle Time, P90 Cycle Time, Throughput (units/hr), Takt Time

Measures actual cycle time for each operation using ACTUAL_START_DATE and ACTUAL_END_DATE from step status records. Compares to takt time to identify bottlenecks.

---

## Yield Domain

### R17 -- Production Yield by Material and Product Mix

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_ORDER_V`
**KPIs:** Yield Rate, Scrap Rate, Material Yield Comparison

Computes yield (QUANTITY_GR / QUANTITY_TO_BUILD) and scrap rate by material number. Identifies materials with consistently low yield across orders.

Key results:
- P110 aggregate yield: 92.8%
- D100 aggregate yield: 71.4%
- P110 outperforms D100 by 21 percentage points

> COLUMN GOTCHA: Use `QUANTITY_GR` (not `ACTUAL_GR_QTY`). Wrong name = column-not-found error.

---

## Labor Domain

### R18 -- Labor Efficiency and Utilization

**Plants:** D100
**MDO Views:** `SAP_MDO_TIME_LOG_V`, `SAP_MDO_ORDER_SCHEDULE_V`
**KPIs:** Labor Capture Rate, Hours per Order, Worker Productivity

Compares actual logged labor hours to planned hours per order. Low capture rate = workers not logging time in SAP DM. This is an SAP DM adoption indicator, not a productivity indicator.

Key results (D100):
- Overall capture rate: ~5% (most labor logged outside SAP DM)
- BRAKE_TEST: 16.9% (highest adoption)
- VALVE ASSEMBLY: 7.1%
- BEBASSEMBLY1 anomaly: 3,264 hrs from 1 entry (data quality flag)

> COLUMN GOTCHA: Column is `WORK_CENTER` with underscore (not `WORKCENTER`).

---

## Compliance Domain

### R19 -- Worker Certification Compliance and Expiry

**Plants:** D100, P110
**MDO Views:** `SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V`
**KPIs:** Certification Compliance Rate, Expired Certifications, Days to Expiry

Audits worker certifications for expiry and compliance. Identifies workers performing operations they may not be certified for. Flags imminent expiry for proactive renewal scheduling.

Key results (D100):
- Compliance rate: 66.7% (18 valid out of 27)
- Longest overdue: I563062 VALVE_ASSY expired 922 days ago
- Most urgent: I821728 VALVE_ASSY expires 2026-12-28 (18 days)
- 100% of valve assemblers have expired certifications

---

## Tooling Domain

### R20 -- Tool Life and Usage Monitoring

**Plants:** D100
**MDO Views:** `SAP_MDO_TOOL_V`, `SAP_MDO_TOOL_USAGE_LOG_V`
**KPIs:** Tool Utilization (hrs), Tool Logging Coverage, PM Risk Score

Tracks tool usage hours and operation counts for life tracking. Compares logging methods (AUTOMATIC, MANUAL, NON_TRACKED). NON_TRACKED tools provide zero usage data -- preventive maintenance blind spot.

Key results (D100):
- 10008979 (Painting equipment): 4,386 hrs (highest utilization)
- DPMA-TORQUE-1 (Valve Assembly): 2,924 hrs
- 43 total tools: 8 automatic (18.6%), 24 manual, 8 NON_TRACKED (zero data)

> TIME UNIT GOTCHA: USAGE_TIME in TOOL_USAGE_LOG_V is in MINUTES. Divide by 60 for hours.

---

## Cross-Report Findings

Three high-impact patterns emerged across multiple reports:

### Finding A: Valve Assembly Multi-Dimensional Risk

The VALVE ASSEMBLY operation in D100 simultaneously holds negative records in five independent reports:

| Dimension | Report | Finding |
|---|---|---|
| Quality | R07, R10, R17 | Highest scrap rate (32%), lowest FPY (68%) |
| Delivery | R15 | Lowest OTD (35.5%) -- 2 of 3 orders late |
| Labor | R18 | Only 7.1% labor capture; 8-worker team |
| Certifications | R19 | 100% of valve assemblers have expired certs |
| Tooling | R20 | 5,420 combined tool-hrs; 3 of 4 tools manual-tracked |

This is not five separate problems. It is one operation that is under-resourced, under-measured, and under-managed. Any improvement program should start here.

---

### Finding B: SAP DM Adoption Gap (D100)

Multiple independent signals indicate SAP DM is in early-adoption phase at D100:

| Signal | Report | Evidence |
|---|---|---|
| Labor not logged | R18 | ~5% labor capture rate across the plant |
| DC checkpoints skipped | R12 | Below 50% collection rate at most work centers |
| Buyoffs incomplete | R13 | Partial signature coverage |
| Certifications not enforced | R19 | 922-day overdue certificate persisting undetected |

This pattern means KPIs derived from SAP DM data under-represent true operational performance. The system is capturing a fraction of shop floor reality. Improving adoption will reveal the true baseline before it improves performance.

---

### Finding C: P110 Process Plant vs D100 Quality Gap

P110 (Process Industry batch operations) outperforms D100 (Discrete assembly) across all measured quality dimensions:

| Metric | P110 | D100 | Gap |
|---|---|---|---|
| Yield | 92.8% | 71.4% | +21.4 pp |
| NC Rate | Lower | Higher | P110 favored |
| Cert Compliance | Higher | 66.7% | P110 favored |

The batch process model is inherently more controllable for certain parameters than discrete assembly. This may reflect genuine process differences or higher SAP DM adoption maturity at P110 vs D100.

---

## KPI Master Reference

| KPI | Formula | Source View(s) | World-Class Target | Reports |
|---|---|---|---|---|
| OEE | Availability x Performance x Quality | OEE_V | >85% | R01-R04 |
| MTBF | Uptime / Failure Count | DOWNTIME_V | Maximize | R02 |
| MTTR | Repair Time / Failure Count | DOWNTIME_V | Minimize | R02-R03 |
| FPY | Good Units / Units Started | SFC_STEP_STATUS_V | >95% | R10 |
| NC Rate | NC Qty / Total Qty | NON_CONFORMANCE_V | <1% | R05-R07 |
| Scrap Rate | QUANTITY_SCRAPPED / QUANTITY_TO_BUILD | ORDER_V | <2% | R07, R17 |
| OTD | On-time Orders / Total Orders | ORDER_SCHEDULE_V + ORDER_V | >95% | R15 |
| Labor Capture | Logged Hrs / Planned Hrs | TIME_LOG_V + ORDER_SCHEDULE_V | >80% | R18 |
| Cert Compliance | Valid Certs / Active Certs | USER_CERTIFICATION_ASSIGNMENT_V | 100% | R19 |
| Tool Utilization | SUM(USAGE_TIME) / 60 | TOOL_USAGE_LOG_V | Varies | R20 |
| Yield | QUANTITY_GR / QUANTITY_TO_BUILD | ORDER_V | >95% | R17 |

---

*Reports Index | SAP DM MDO Knowledge Base | Generated 2026-12-10*
