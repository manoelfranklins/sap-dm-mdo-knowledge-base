---
type: report
tags: [dm/mdo, dm/report, dm/production, dm/schedule-adherence, dm/otd, dm/discrete, dm/order-management, dm/planning]
plant: D100
industry: Discrete Manufacturing
kpis: [OTD-Rate, Start-Delay-Days, Lateness-Days, Schedule-Dispatch-Rate, On-Time-Completion-Rate]
mdos: [Order, OrderSchedule]
generated: 2026-12-10
---

# R15 - Schedule Adherence and On-Time Completion

> Order-level and operation-level schedule adherence for plant D100 (Discrete Manufacturing). Answers: "What fraction of production orders complete on time, how late are the late ones, which materials drive the most schedule deviation, and do operations get dispatched as planned?" -- the planning accuracy dashboard for D100 discrete production.

## Executive summary

- **D100 overall OTD rate is 46.3%** (577 of 1,247 COMPLETED orders with schedule data completed on or before scheduled completion). Fewer than half of D100 orders finish on schedule.
- **Late orders are severely late**: Of 670 late completions, 467 (69.7%) were more than 3 months late. Average lateness for late orders: 292 days. Max lateness: 1,098 days (DXY00174100 valve).
- **October 2026 mass closure crushed the monthly metric**: 196 orders closed in October 2026 had a 3.1% OTD rate (190 late, avg 475 days late) -- these are stale orders being administratively closed, not production failing in real time. Excluding October, the trailing 12-month OTD rate is significantly higher.
- **DXY00174100 (valve) drives 50% of all late completions**: 332 of 670 late orders are valves, with average lateness of 384 days. MZ_BR_F0001 (brake) has only 14.0% OTD (136 orders, avg 273 days late).
- **Fast-cycle products achieve 93-94% OTD**: MZ_VS_FG01 (94.4%) and MZ-FG-AU-DB (93.5%) are D100's planning benchmarks. Both have zero scrap and sub-5-hour actual cycle times (R14).
- **Average start delay is 40 days for COMPLETED orders**: Orders do not start on their SCHEDULED_START date -- they are released an average of 40 days late relative to schedule, compounding downstream lateness.
- **D100 has 7,482 operation schedule records across 2,166 orders**: Dispatch coverage is excellent (71.4% of operation records are DISPATCHED). The bottleneck is not scheduling coverage -- it is execution velocity after release.

## Business questions answered

- What is the overall on-time delivery rate for D100 production orders?
- How are late orders distributed by lateness severity?
- Which materials have the worst and best OTD performance?
- How much later than scheduled are orders actually starting?
- Are operations being dispatched as planned, and what is the dispatch coverage?
- Is the OTD trend improving or deteriorating over recent months?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[Order]] `SAP_MDO_ORDER_V` | Master order record with planned, scheduled, and actual dates | PLANT, EXECUTION_STATUS, RELEASE_STATUS, MATERIAL, PLANNED_START, PLANNED_COMPLETION, SCHEDULED_START, SCHEDULED_COMPLETION, ACTUAL_START_DATE, ACTUAL_COMPLETION_DATE |
| [[OrderSchedule]] `SAP_MDO_ORDER_SCHEDULE_V` | Per-operation scheduling details with dispatch flag | PLANT, MFG_ORDER, OPERATION_ACTIVITY, WORKCENTER, START_DATE_TIME, END_DATE_TIME, DISPATCHED, PLAN_PROCESSING_TIME, PLAN_SETUP_TIME, IS_DELETED |

**Structural notes:**
- SCHEDULED_COMPLETION and ACTUAL_COMPLETION_DATE are date-only columns (not timestamp) in ORDER_V -- DAYS_BETWEEN works directly
- ORDER_SCHEDULE_V has IS_DELETED column -- filter to `IS_DELETED = 'false'`
- DISPATCHED in ORDER_SCHEDULE_V is text boolean ('true'/'false')
- PLAN_PROCESSING_TIME and PLAN_SETUP_TIME are in minutes (NVARCHAR -- CAST for math)
- Three date columns in ORDER_V: PLANNED (from ERP planning run), SCHEDULED (after scheduling/sequencing), ACTUAL (shopfloor execution)

## Method and KPI definitions

**On-Time Delivery (OTD) rate**
`Orders with ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION / Total completed orders with both dates populated`. Measures whether orders complete within their committed schedule window. Orders without SCHEDULED_COMPLETION are excluded (1,260 total COMPLETED; 13 have no schedule data).

**Start delay**
`DAYS_BETWEEN(SCHEDULED_START, ACTUAL_START_DATE)`. Positive = started after schedule, negative = started early. This is the planning slip: how much later than the committed schedule does actual production begin?

**Lateness severity brackets**
- On time: ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION
- Slightly late: 1-7 days late
- Moderately late: 8-30 days late
- Significantly late: 31-90 days late
- Severely late: >90 days late

**Dispatch rate**
`DISPATCHED records / Total schedule records`. Measures whether the REO/scheduling system has assigned operations to resources and time slots. High dispatch rate with low OTD means operations are planned but execution fails to follow the plan.

## The SQL

```sql
-- Order-level schedule adherence by status (D100)
SELECT
  EXECUTION_STATUS,
  COUNT(*) AS TOTAL_ORDERS,
  SUM(CASE WHEN ACTUAL_START_DATE IS NOT NULL AND SCHEDULED_START IS NOT NULL 
      AND ACTUAL_START_DATE > SCHEDULED_START THEN 1 ELSE 0 END) AS LATE_START,
  SUM(CASE WHEN ACTUAL_START_DATE IS NOT NULL AND SCHEDULED_START IS NOT NULL 
      AND ACTUAL_START_DATE <= SCHEDULED_START THEN 1 ELSE 0 END) AS ON_TIME_OR_EARLY_START,
  ROUND(AVG(CASE WHEN ACTUAL_START_DATE IS NOT NULL AND SCHEDULED_START IS NOT NULL
      THEN DAYS_BETWEEN(SCHEDULED_START, ACTUAL_START_DATE) ELSE NULL END), 1) AS AVG_START_DELAY_DAYS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
GROUP BY EXECUTION_STATUS;
```

```sql
-- On-time completion rate by material (D100, COMPLETED, >=5 orders)
SELECT
  MATERIAL,
  COUNT(*) AS COMPLETED_ORDERS,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION THEN 1 ELSE 0 END) AS ON_TIME,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION THEN 1 ELSE 0 END) AS LATE,
  ROUND(SUM(CASE WHEN ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION THEN 1 ELSE 0 END) * 100.0 
        / NULLIF(COUNT(*), 0), 1) AS OTD_PCT,
  ROUND(AVG(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      THEN DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) ELSE NULL END), 0) AS AVG_LATE_DAYS,
  MAX(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      THEN DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) ELSE NULL END) AS MAX_LATE_DAYS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100' AND EXECUTION_STATUS = 'COMPLETED'
  AND ACTUAL_COMPLETION_DATE IS NOT NULL AND SCHEDULED_COMPLETION IS NOT NULL
GROUP BY MATERIAL HAVING COUNT(*) >= 5
ORDER BY COMPLETED_ORDERS DESC;
```

```sql
-- Overall OTD summary and lateness distribution (D100)
SELECT
  COUNT(*) AS ORDERS_WITH_SCHED,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION THEN 1 ELSE 0 END) AS ON_TIME,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION THEN 1 ELSE 0 END) AS LATE,
  ROUND(SUM(CASE WHEN ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION THEN 1 ELSE 0 END) 
        * 100.0 / COUNT(*), 1) AS OTD_PCT,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      AND DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) <= 7 THEN 1 ELSE 0 END) AS LATE_1W,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      AND DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) BETWEEN 8 AND 30 THEN 1 ELSE 0 END) AS LATE_1M,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      AND DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) BETWEEN 31 AND 90 THEN 1 ELSE 0 END) AS LATE_3M,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      AND DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) > 90 THEN 1 ELSE 0 END) AS LATE_OVER_3M,
  ROUND(AVG(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      THEN DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) ELSE NULL END), 0) AS AVG_LATENESS_DAYS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100' AND EXECUTION_STATUS = 'COMPLETED'
  AND ACTUAL_COMPLETION_DATE IS NOT NULL AND SCHEDULED_COMPLETION IS NOT NULL;
```

```sql
-- Monthly OTD trend (D100, COMPLETED)
SELECT
  SUBSTR(ACTUAL_COMPLETION_DATE, 1, 7) AS MONTH,
  COUNT(*) AS COMPLETED,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION THEN 1 ELSE 0 END) AS ON_TIME,
  SUM(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION THEN 1 ELSE 0 END) AS LATE,
  ROUND(SUM(CASE WHEN ACTUAL_COMPLETION_DATE <= SCHEDULED_COMPLETION THEN 1 ELSE 0 END) 
        * 100.0 / NULLIF(COUNT(*), 0), 1) AS OTD_PCT,
  ROUND(AVG(CASE WHEN ACTUAL_COMPLETION_DATE > SCHEDULED_COMPLETION 
      THEN DAYS_BETWEEN(SCHEDULED_COMPLETION, ACTUAL_COMPLETION_DATE) ELSE NULL END), 0) AS AVG_LATE_DAYS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100' AND EXECUTION_STATUS = 'COMPLETED'
  AND ACTUAL_COMPLETION_DATE IS NOT NULL AND SCHEDULED_COMPLETION IS NOT NULL
GROUP BY SUBSTR(ACTUAL_COMPLETION_DATE, 1, 7)
ORDER BY MONTH DESC LIMIT 18;
```

## Findings

### Table 1: D100 overall OTD summary (COMPLETED orders with schedule data)

| Metric | Value |
|---|---|
| Total completed orders with schedule data | 1,247 |
| On-time completions | 577 (46.3%) |
| Late completions | 670 (53.7%) |
| Late by 1-7 days | 89 |
| Late by 8-30 days | 60 |
| Late by 31-90 days | 54 |
| **Late by >90 days** | **467** |
| Average lateness for late orders | **292 days** |
| Maximum lateness | 1,098 days |

**More than 37% of all completed D100 orders (467 of 1,247) finished more than 3 months late.** This is not schedule noise -- it reflects systemic inability to close orders within their planned window, consistent with R14's WIP aging findings.

### Table 2: OTD rate by material (top materials by completed orders)

| Material | Completed | On-Time | Late | OTD % | Avg Late Days | Max Late Days |
|---|---|---|---|---|---|---|
| **DXY00174100** | **515** | 183 | **332** | **35.5%** | 384 | 1,098 |
| **MZ_BR_F0001** | **136** | 19 | 117 | **14.0%** | 273 | 1,004 |
| D500_FG_001 | 134 | 82 | 52 | 61.2% | 100 | 790 |
| S18181234 | 117 | 74 | 43 | 63.2% | 234 | 539 |
| **MZ-FG-AU-DB** | **31** | 29 | 2 | **93.5%** | 0 | -- |
| D18184458 | 28 | 13 | 15 | 46.4% | 521 | 1,035 |
| MZ-FG-AU100001 | 22 | 17 | 5 | 77.3% | 93 | 216 |
| WM212938 | 21 | 9 | 12 | 42.9% | 24 | 35 |
| M006393C036 | 18 | 16 | 2 | 88.9% | 3 | 5 |
| **MZ_VS_FG01** | **18** | 17 | 1 | **94.4%** | 13 | 13 |
| AEBFP2 | 9 | 0 | 9 | 0.0% | 257 | 381 |
| MZ_VS_FG02 | 13 | 12 | 1 | 92.3% | 8 | 8 |
| MZ-FG-AU-IC1 | 12 | 4 | 8 | 33.3% | 101 | 725 |

**DXY00174100 and MZ_BR_F0001 together account for 449 of 670 late completions (67%)** -- the valve and brake lines are the primary OTD drivers. AEBFP2 (AE product family, 9 completed) has 0% OTD with avg 257 days late -- every single completed order was late.

### Table 3: Start delay analysis by execution status (D100)

| Status | Orders | Late Start | On-Time/Early Start | Avg Start Delay (days) |
|---|---|---|---|---|
| NOT_IN_EXECUTION | 2,144 | 64 | 434 | +7.9 |
| **COMPLETED** | **1,259** | **271** | **989** | **+40.0** |
| ACTIVE | 298 | 49 | 249 | +13.5 |
| DISCARDED | 163 | 5 | 34 | +13.0 |
| HOLD | 10 | -- | 10 | -26.1 |

**Completed orders started an average of 40 days after their scheduled start** -- over a month of planning slip before production even begins. For ACTIVE orders, start delay is +13.5 days (better -- these are orders still in execution, recently released). The HOLD orders show -26.1 days (released early then paused), which is an unusual pattern.

### Table 4: Operation dispatch coverage by operation (D100 top 10)

| Operation | Workcenter | Records | Dispatched | % Dispatched | Avg Plan Processing (min) |
|---|---|---|---|---|---|
| VALVE ASSEMBLY | VAL_ASSY | 798 | 798 | 100.0% | 4,913.5 |
| VALVE QUALITY | VAL_QUAL | 798 | 797 | 99.9% | 190.2 |
| VALVE ASSEMBLY BLUE | VAL_ASSY | 505 | 504 | 99.8% | 6,240.0 |
| PAINTING | DCBR-PA1 | 246 | 246 | 100.0% | 44,853.7 |
| ASSEMBLY | DCBR-A1 | 231 | 231 | 100.0% | 23,719.5 |
| QUAL | -- | 188 | 1 | 0.5% | 3,319.2 |
| INSPECTION | DCBR-I1 | 185 | 185 | 100.0% | 18,866.0 |
| VALVE QUALITY | -- | 185 | 0 | 0.0% | 0.0 |
| VALVE ASSEMBLY WHITE | VAL_ASSY | 184 | 184 | 100.0% | 4,653.3 |
| ASSY | -- | 165 | 1 | 0.6% | 18,208.8 |

**Operations with an assigned workcenter have near-100% dispatch rates** -- the scheduling system is correctly placing these on the capacity calendar. Operations without a workcenter assignment (QUAL, VALVE QUALITY with blank workcenter, ASSY with blank) have 0-1% dispatch rates -- these are routing steps without resource assignment in the master data, so the REO engine cannot schedule them.

**PAINTING (DCBR-PA1) has the longest planned processing time: 44,854 minutes (747 hours = 31 days).** This is by far the most capacity-intensive step in the brake line -- a single paint operation consumes a full month of planned resource time. Cross-reference with R18 (labor efficiency) will show whether this reflects actual work content or over-estimated standard times.

### Table 5: Monthly OTD trend (selected months)

| Month | Completed | On-Time | Late | OTD % | Avg Late Days |
|---|---|---|---|---|---|
| 2026-12 | 7 | 2 | 5 | 28.6% | 32 |
| 2026-11 | 11 | 8 | 3 | 72.7% | 28 |
| **2026-10** | **196** | **6** | **190** | **3.1%** | **475** |
| 2026-09 | 30 | 18 | 12 | 60.0% | 280 |
| 2026-08 | 50 | 19 | 31 | 38.0% | 736 |
| **2026-07** | **48** | **42** | 6 | **87.5%** | 24 |
| 2026-06 | 30 | 23 | 7 | 76.7% | 300 |
| 2026-05 | 15 | 11 | 4 | 73.3% | 294 |
| 2026-04 | 42 | 12 | 30 | 28.6% | 78 |
| 2026-03 | 40 | 30 | 10 | 75.0% | 105 |
| 2026-02 | 35 | 25 | 10 | 71.4% | 103 |
| 2025-11 | 69 | 39 | 30 | 56.5% | 232 |
| 2025-08 | 10 | 10 | 0 | **100.0%** | -- |

**October 2026 dominates the statistical pool** -- 196 stale-order closures at 3.1% OTD pull the overall rate down to 46.3%. For the 11 non-October 2026 months (Jan-Sep, Nov-Dec 2026), OTD ranges between 28.6% (Apr, Dec) and 87.5% (Jul). The underlying D100 OTD capability appears to be 55-75% when normal production is running, with periodic dips when aged orders are batch-closed.

## Insights and recommendations

1. **The 46.3% OTD rate is structurally misleading without the October 2026 context.** Of the 670 late completions, 190 (28%) are from the October 2026 mass-closure event (R14 finding). These were stale orders closed after months or years, not production orders that slipped schedule in normal operation. Separating "normal lateness" from "stale-order dispositions" is essential for a credible OTD KPI. Recommendation: exclude orders with actual elapsed time >2x their scheduled duration from the OTD calculation, or report separately as WIP dispositions.

2. **DXY00174100 (valve) has 332 late completions averaging 384 days late -- this is the single biggest schedule adherence problem in D100.** The 1,098-day maximum lateness for a valve order means an order was 3 years overdue when it finally closed. Combined with R14 findings (44 still ACTIVE, avg 431 days old), the valve line has a systematic inability to close orders within any reasonable planning window. Root cause investigation should focus on whether VALVE QUALITY (the inspection step with 21 buyoff supervisors from R13) is a release bottleneck.

3. **PAINTING at 44,854 minutes (747 hours) planned processing time is the capacity choke in the brake line.** If brake orders (MZ_BR_F0001) are queued behind a 31-day paint operation, any demand spike creates a ripple lateness effect. The 14.0% OTD for brake orders and avg 273-day lateness could partly be explained by paint capacity constraints. Cross-reference with R16 (cycle time by operation) to see actual vs. planned paint time.

4. **Operations without workcenter assignments have near-zero dispatch rates.** QUAL (188 records, 0.5% dispatched) and ASSY (165 records, 0.6% dispatched) are unscheduled because there is no workcenter in their master data. These are ghost operations in the routing -- they exist in the scheduling view but cannot be capacity-planned or sequenced. Result: the system cannot honor their lead times in schedule calculations, compounding lateness.

5. **Start delay (+40 days for completed orders) compounds the lateness cascade.** If an order starts 40 days late, it needs to execute 40 days faster than planned to still complete on time -- which is essentially impossible. The start delay is likely driven by: (a) waiting for RELEASABLE orders to be released (R14 showed 1,267 RELEASABLE orders pending), (b) component availability, or (c) capacity saturation. Releasing RELEASABLE orders faster would directly improve OTD without any operational changes.

6. **July 2026 (87.5% OTD, 24 avg late days) is the benchmark month.** Investigating what was different in July -- specific materials, batch sizes, operator assignments, or no stale-order batch closures -- could identify the conditions under which D100's OTD reaches world-class levels. R14 showed July 2026 had 6,383 GR qty in 48 orders (133 units/order), suggesting high-volume, fast-cycle production dominated that month rather than the valve/brake complex lines.

7. **P110 schedule adherence was not analyzed in this report.** ORDER_SCHEDULE_V contains 3,428 P110 schedule records across 928 orders with reasonable dispatch rates (45.9%). A parallel analysis for P110 is planned for R17 (Production Yield and Mix), which will incorporate batch scheduling adherence for the bioreactor operations.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- ORDER_SCHEDULE_V: add `WHERE IS_DELETED = 'false'`
- SCHEDULED_COMPLETION and ACTUAL_COMPLETION_DATE are date columns -- DAYS_BETWEEN works directly
- OTD denominator = only orders where both ACTUAL_COMPLETION_DATE and SCHEDULED_COMPLETION are NOT NULL
- PLAN_PROCESSING_TIME in ORDER_SCHEDULE_V is in minutes (NVARCHAR -- CAST to DECIMAL)
- Exclude orders with ACTUAL_COMPLETION_DATE IS NULL from OTD (they have not yet completed)

## Related

- [[R14 - Order Execution Status and WIP Aging]] -- WIP aging is the root cause behind stale-order closures that inflate lateness metrics
- [[R16 - Cycle Time and Throughput by Operation]] -- actual operation processing times vs planned, to identify cycle time overruns within orders
- [[R13 - Buyoff and Electronic Signature Compliance]] -- VALVE QUALITY inspection (R13 step 0030) may be a schedule bottleneck
- [[R18 - Labor Efficiency and Utilization]] -- labor constraints behind PAINTING capacity bottleneck
- [[R10 - Scrap and First Pass Yield by Operation]] -- rework loops extend order duration and drive lateness
- [[00 - Reports Index]]
