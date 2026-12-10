---
type: report
tags: [dm/mdo, dm/report, dm/production, dm/wip, dm/order-management, dm/discrete, dm/schedule-adherence, dm/aging]
plant: D100
industry: Discrete Manufacturing
kpis: [WIP-Aging, Order-Completion-Rate, GR-Rate, Discarded-Order-Rate, Active-Order-Count]
mdos: [Order, OrderSchedule, OrderExecutionStatusText]
generated: 2026-12-10
---

# R14 - Order Execution Status and WIP Aging

> Manufacturing order portfolio analysis for plant D100 (Discrete Manufacturing). Answers: "What is the status distribution of all production orders, how old is the WIP in the shop floor, which materials have the most stalled or aged orders, and are discarded orders a significant loss vector?" -- the order backlog and WIP health dashboard for D100 discrete production.

## Executive summary

- **D100 has 297 ACTIVE orders** (238 ACTIVE/RELEASED + 59 ACTIVE/PARTIALLY_RELEASED) currently in execution. DXY00174100 (valve) leads with 44 active orders; MZ_BR_F0001 (brake) has 31 active orders.
- **WIP aging is severe**: Of 297 active orders with known start dates, the majority are over 90 days old. D18184458 has 26 of 28 active orders (93%) older than 1 year. DXY00174100 has 15 of 44 active orders (34%) older than 1 year. Orders from May 2023 (1,300+ days) are still marked ACTIVE.
- **Goods receipt (GR) rate on COMPLETED orders is 84.56%** (24,372 qty GR against 28,821 ordered). The remaining 15.44% is scrapped or lost -- consistent with R10/R11 findings on DXY00174100 and MZ_BR_F0001 high scrap rates.
- **1,267 orders are RELEASABLE but not yet released** -- an active backlog of 38,527 units awaiting production release. These are production-ready orders pending scheduling action.
- **163 orders are DISCARDED** (95 NOT_RELEASABLE + 68 RELEASED). The released-then-discarded category (68 orders) represents orders that entered execution but were cancelled -- 40 qty GR and 29 scrapped before cancellation.
- **ACTUAL_DURATION_IN_SECONDS vs SCHEDULED shows extreme overruns** -- but this is elapsed calendar time, not processing time. DXY00174100 avg elapsed 5,072 hrs vs 163 hrs scheduled. This reflects orders remaining ACTIVE for months, not machine inefficiency.

## Business questions answered

- How many production orders are currently active, completed, discarded, or held in D100?
- Which materials have the most aged WIP and what is the oldest open order date?
- What is the goods receipt completion rate across the completed order portfolio?
- How do actual order durations compare to scheduled durations?
- Are discarded orders a significant production waste vector?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[Order]] `SAP_MDO_ORDER_V` | Master order record: status, quantity, dates, material | PLANT, MFG_ORDER, ORDER_TYPE, EXECUTION_STATUS, RELEASE_STATUS, MATERIAL, QUANTITY_TO_BUILD, QUANTITY_GR, QUANTITY_SCRAPPED, QUANTITY_RELEASED, ACTUAL_START, ACTUAL_COMPLETION, SCHEDULED_START, SCHEDULED_COMPLETION, ACTUAL_DURATION_IN_SECONDS, SCHEDULED_DURATION_IN_SECONDS, PLANNED_DURATION_IN_SECONDS |
| [[OrderExecutionStatusText]] `SAP_MDO_ORDER_EXECUTION_STATUS_TEXT_V` | Human-readable status text | ORDER_STATUS, ORDER_STATUS_TEXT |
| [[OrderSchedule]] `SAP_MDO_ORDER_SCHEDULE_V` | Detailed scheduling information per order | (see R15 for schedule adherence deep dive) |

**Structural notes:**
- EXECUTION_STATUS values: ACTIVE, COMPLETED, DISCARDED, NOT_IN_EXECUTION, HOLD, CLOSED
- RELEASE_STATUS values: RELEASED, PARTIALLY_RELEASED, RELEASABLE, PARTIALLY_CREATED, NOT_RELEASABLE, HOLD
- ACTUAL_DURATION_IN_SECONDS = elapsed calendar time from ACTUAL_START to ACTUAL_COMPLETION (not machine cycle time)
- QUANTITY_TO_BUILD, QUANTITY_GR, QUANTITY_SCRAPPED, QUANTITY_RELEASED are NVARCHAR -- CAST to DECIMAL(18,4) for math
- G_MATERIAL and similar generic test materials have absurdly large planned quantities (100M, 1B) -- filter or note when aggregating total quantities

## Method and KPI definitions

**GR rate (Goods Receipt completion rate)**
`QUANTITY_GR / QUANTITY_TO_BUILD` for COMPLETED orders. Measures what fraction of planned production was actually received in stock. Remainder is scrapped or lost.

**WIP aging**
Days elapsed since ACTUAL_START_DATE for orders still ACTIVE (no ACTUAL_COMPLETION). Age brackets: Fresh (<90 days), Aging (90-365 days), Stale (>365 days). Stale WIP represents production that started but has not progressed to completion in over a year -- often indicates stalled SFCs, missing components, or administrative oversight.

**Order overrun rate**
`(ACTUAL_DURATION_IN_SECONDS - SCHEDULED_DURATION_IN_SECONDS) / SCHEDULED_DURATION_IN_SECONDS`. Because ACTUAL_DURATION is elapsed calendar time (not pure processing time), extreme positive overruns indicate orders that were started and left open for months before completing -- not necessarily processing inefficiency.

**Discarded order rate**
`DISCARDED orders / (DISCARDED + COMPLETED + ACTIVE orders)`. Orders discarded after release represent cancelled production runs where material may have been consumed.

## The SQL

```sql
-- Order execution status distribution (D100)
SELECT
  EXECUTION_STATUS,
  RELEASE_STATUS,
  COUNT(*) AS ORDER_COUNT,
  COUNT(DISTINCT MATERIAL) AS MATERIALS,
  SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))) AS TOTAL_QTY,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS TOTAL_GR,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED,
  ROUND(SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) * 100.0 / NULLIF(SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))), 0), 2) AS GR_RATE_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
GROUP BY EXECUTION_STATUS, RELEASE_STATUS
ORDER BY ORDER_COUNT DESC;
```

```sql
-- Active WIP breakdown by material and age bracket (D100)
SELECT
  MATERIAL,
  COUNT(*) AS ACTIVE_ORDERS,
  SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))) AS WIP_QTY,
  ROUND(AVG(DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE)), 0) AS AVG_AGE_DAYS,
  SUM(CASE WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) > 365 THEN 1 ELSE 0 END) AS ORDERS_OVER_1YR,
  SUM(CASE WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) BETWEEN 90 AND 365 THEN 1 ELSE 0 END) AS ORDERS_90D_TO_1YR,
  SUM(CASE WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) < 90 THEN 1 ELSE 0 END) AS ORDERS_UNDER_90D
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
  AND EXECUTION_STATUS = 'ACTIVE'
  AND ACTUAL_START_DATE IS NOT NULL
GROUP BY MATERIAL
ORDER BY ACTIVE_ORDERS DESC;
```

```sql
-- Completed orders: actual vs scheduled duration by material (D100)
SELECT
  MATERIAL,
  COUNT(*) AS COMPLETED_ORDERS,
  ROUND(AVG(CAST(ACTUAL_DURATION_IN_SECONDS AS DECIMAL(18,4))) / 3600, 2) AS AVG_ACTUAL_HRS,
  ROUND(AVG(CAST(SCHEDULED_DURATION_IN_SECONDS AS DECIMAL(18,4))) / 3600, 2) AS AVG_SCHED_HRS,
  ROUND(AVG((CAST(ACTUAL_DURATION_IN_SECONDS AS DECIMAL(18,4)) - CAST(SCHEDULED_DURATION_IN_SECONDS AS DECIMAL(18,4)))
    / NULLIF(CAST(SCHEDULED_DURATION_IN_SECONDS AS DECIMAL(18,4)), 0) * 100), 1) AS AVG_OVERRUN_PCT,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS TOTAL_GR,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
  AND EXECUTION_STATUS = 'COMPLETED'
  AND ACTUAL_DURATION_IN_SECONDS IS NOT NULL
  AND SCHEDULED_DURATION_IN_SECONDS IS NOT NULL
  AND CAST(ACTUAL_DURATION_IN_SECONDS AS DECIMAL(18,4)) > 0
  AND CAST(SCHEDULED_DURATION_IN_SECONDS AS DECIMAL(18,4)) > 0
GROUP BY MATERIAL
ORDER BY COMPLETED_ORDERS DESC;
```

```sql
-- Monthly order completions trend (D100)
SELECT
  SUBSTR(ACTUAL_COMPLETION, 1, 7) AS MONTH,
  COUNT(*) AS COMPLETED_ORDERS,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS QTY_COMPLETED,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS QTY_SCRAPPED,
  ROUND(AVG(CAST(ACTUAL_DURATION_IN_SECONDS AS DECIMAL(18,4))) / 3600, 1) AS AVG_ACTUAL_HRS,
  COUNT(DISTINCT MATERIAL) AS MATERIALS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
  AND EXECUTION_STATUS = 'COMPLETED'
  AND ACTUAL_COMPLETION IS NOT NULL AND ACTUAL_COMPLETION != ''
GROUP BY SUBSTR(ACTUAL_COMPLETION, 1, 7)
ORDER BY MONTH DESC
LIMIT 24;
```

## Findings

### Table 1: D100 order portfolio status distribution

| Execution Status | Release Status | Orders | Materials | Total Qty | GR Qty | Scrapped | GR Rate % |
|---|---|---|---|---|---|---|---|
| NOT_IN_EXECUTION | RELEASABLE | 1,267 | 79 | 38,528 | 0 | 0 | -- |
| **COMPLETED** | **RELEASED** | **1,259** | **62** | **28,821** | **24,372** | **3,776** | **84.56%** |
| NOT_IN_EXECUTION | RELEASED | 500 | 84 | 2,632,469 | 2,504,279 | 142 | 95.13% |
| NOT_IN_EXECUTION | PARTIALLY_RELEASED | 281 | 34 | -- | -- | -- | -- |
| **ACTIVE** | **RELEASED** | **238** | **67** | **72,394** | **21,906** | **899** | **30.26%** |
| DISCARDED | NOT_RELEASABLE | 95 | 26 | 106,395 | 19 | 8 | 0.02% |
| NOT_IN_EXECUTION | PARTIALLY_CREATED | 94 | 12 | 500 | 0 | 0 | -- |
| DISCARDED | RELEASED | 68 | 21 | 5,402 | 327 | 125 | 6.05% |
| **ACTIVE** | **PARTIALLY_RELEASED** | **59** | **20** | -- | 6,023 | 665 | -- |
| HOLD | RELEASED/PART. | 10 | 2-3 | 29 | -- | -- | -- |

**Total ACTIVE orders: 297.** Total DISCARDED orders: 163. Total orders awaiting release: 1,267.

The NOT_IN_EXECUTION / RELEASED (500 orders, 2.6M qty, 95.13% GR rate) is likely historical data for repetitive manufacturing orders that were released, completed via SFC confirmation, and not explicitly closed to COMPLETED status -- a common SAP DM configuration for high-volume production.

### Table 2: Active WIP by material (top 15)

| Material | Active Orders | WIP Qty | Avg Age (days) | >1 Year | 90d-1yr | <90d |
|---|---|---|---|---|---|---|
| **DXY00174100** | **44** | 211 | 431 | 15 | 16 | 13 |
| **MZ_BR_F0001** | **31** | -- | 407 | 9 | 21 | 1 |
| **D18184458** | **28** | 245 | 1,044 | **26** | 2 | 0 |
| S18181234 | 26 | 108 | 650 | 22 | 3 | 1 |
| D800_FG_001 | 12 | 60 | 1,111 | 12 | 0 | 0 |
| D18181234 | 10 | 27 | 1,087 | 10 | 0 | 0 |
| MZ-SFG-AU-CA1015 | 8 | 1,306 | 722 | 5 | 3 | 0 |
| AEBFBD1 | 7 | 1,100 | 377 | 3 | 3 | 1 |
| MZ-KM-CM122 | 6 | 330 | 1,149 | 6 | 0 | 0 |
| AEBFB01 | 5 | 890 | 920 | 5 | 0 | 0 |
| FRONT_LIGHT | 5 | 500 | 728 | 4 | 1 | 0 |
| D500_FG_001 | 5 | 16 | 570 | 2 | 2 | 1 |
| GST07007004000600A | 5 | 24,900 | 1,127 | 5 | 0 | 0 |
| D400_SA_01 | 4 | 1,106 | 37 | 0 | 0 | 4 |
| MZ-FG-AU100001 | 4 | 4 | 106 | 0 | 2 | 2 |

**D18184458 is the most stale WIP**: 26 of 28 active orders are over 1 year old, oldest started May 2023 (1,305 days). D800_FG_001 and MZ-KM-CM122 have 100% of their active orders over 1 year old. Combined, there are approximately 150+ active orders that are over 1 year old in D100 -- stale WIP that likely represents cancelled or indefinitely paused production.

### Table 3: Completed order duration analysis (top 10 by order count)

| Material | Completed | Avg Actual Hrs | Avg Sched Hrs | Avg Overrun % | GR Qty | Scrapped |
|---|---|---|---|---|---|---|
| DXY00174100 | 439 | 5,072.5 | 163.7 | 284,344% | 335 | 526 |
| D500_FG_001 | 134 | 817.7 | 48.2 | 23,769% | 1,477 | 73 |
| S18181234 | 108 | 1,553.5 | 5.8 | 189,726% | 107 | 65 |
| MZ_BR_F0001 | 108 | 5,550.1 | 68.7 | 137,375% | 285 | 541 |
| MZ-FG-AU-DB | 31 | 1.7 | 3.4 | **-84.7%** | 140 | 0 |
| D18184458 | 26 | 6,744.5 | 25.6 | 118,678% | 24 | 30 |
| MZ-FG-AU100001 | 22 | 511.7 | 129.9 | +161.9% | 22 | 0 |
| WM212938 | 21 | 251.3 | 6.0 | 9,441% | 2 | 20 |
| MZ_VS_FG01 | 18 | 0.03 | 0.74 | **-95.3%** | 47 | 0 |
| M006393C036 | 18 | 5.5 | 63.0 | **-23.2%** | 163 | 10 |

**Important interpretation note**: These "overrun" percentages are elapsed calendar time metrics, not processing efficiency metrics. DXY00174100's 284,344% overrun means orders spent an average of 5,072 hours (211 days) in elapsed time from start to completion vs. a 163-hour (6.8-day) schedule. This includes weekends, downtime, waiting, and any periods the order was paused. It is NOT a signal that the valve manufacturing operation takes 2,900x longer than expected; it means orders accumulate WIP age rather than flowing to completion promptly.

Three materials show negative overruns (completed faster than scheduled): MZ-FG-AU-DB (-84.7%), MZ_VS_FG01 (-95.3%), M006393C036 (-23.2%). These are likely high-volume repetitive items or automated operations.

### Table 4: Monthly order completions (selected months)

| Month | Completed | GR Qty | Scrapped | Avg Actual Hrs | Materials |
|---|---|---|---|---|---|
| 2026-12 | 7 | 9 | 0 | 21.0 | 1 |
| 2026-11 | 11 | 61 | 0 | 12.4 | 6 |
| **2026-10** | **196** | **51** | **585** | 7,463 | 2 |
| 2026-09 | 30 | 593 | 20 | 2,663 | 8 |
| 2026-08 | 50 | 35 | 66 | 10,889 | 9 |
| **2026-07** | **48** | **6,383** | **14** | 80.4 | 9 |
| 2026-06 | 30 | 81 | 0 | 1,672 | 12 |
| 2026-05 | 15 | 18 | 0 | 9.4 | 6 |
| 2026-04 | 42 | 84 | 2 | 840 | 11 |
| 2025-11 | 69 | 101 | 6 | 2,320 | 10 |
| **2025-01** | **78** | **1,463** | **49** | 2,388 | 7 |

**October 2026 anomaly**: 196 orders completed but only 51 GR qty with 585 scrapped. This is a mass scrap event -- 11.5 units scrapped for every unit GR'd. This likely corresponds to the valve and brake high-scrap months (R10 findings). The 7,463 avg hours elapsed confirms these were old stale orders being closed/dispositioned rather than fresh production.

**July 2026 spike**: 6,383 GR qty in 48 orders (avg 133 units/order) -- a high-volume productive month, likely driven by D500_FG_001 or MZ-FG-AU-DB (the high-volume, fast-cycle materials).

### Table 5: Discarded orders by material

| Material | Type | Release Status | Discarded | Qty | GR | Scrapped |
|---|---|---|---|---|---|---|
| D500_FG_001 | PRODUCTION | RELEASED | 24 | 93 | 40 | 29 |
| DXY00174100 | PRODUCTION | NOT_RELEASABLE | 23 | 115 | 0 | 0 |
| MZ_BR_F0001 | PRODUCTION | NOT_RELEASABLE | 11 | 2,053 | 3 | 1 |
| AEBFB02 | PRODUCTION | NOT_RELEASABLE | 9 | 1,800 | 0 | 0 |
| MZ_BR_F0001 | PRODUCTION | RELEASED | 8 | 1,224 | 3 | 3 |
| DXY00174100 | PRODUCTION | RELEASED | 7 | 15 | 3 | 0 |
| S18181234 | PRODUCTION | NOT_RELEASABLE | 6 | 24 | 0 | 0 |

DISCARDED/NOT_RELEASABLE orders (95 total) are orders that were created but never entered production -- they can be administratively cancelled without material impact. DISCARDED/RELEASED orders (68 total) are more concerning: orders that entered execution and were then cancelled. D500_FG_001 leads with 24 cancelled production orders where 40 qty was already GR'd and 29 scrapped before cancellation.

## Insights and recommendations

1. **D18484458 (28 active orders, 26 over 1 year old) is the most stale WIP problem in D100.** Oldest started May 2023 (1,305 days). With only 24 qty GR'd out of 54 ordered across all completed D18484458 orders, this product has a poor completion profile. Recommend immediate review: are these orders physically in-progress, or have the SFCs been abandoned on the floor? If the material is discontinued or the orders are no longer valid, they should be DISCARDED to clean the WIP register.

2. **October 2026 mass scrap event (585 scrapped, 51 GR'd) requires investigation.** The pattern of 196 orders completing in one month with 11.5 scrap units per GR unit is not normal production -- it is likely a batch closure of old, stale orders where SFCs were scrapped and orders forcibly closed. Cross-referencing with R09 NC data and R10 scrap data would confirm whether this was a shop floor cleanup or a genuine production failure event.

3. **1,267 RELEASABLE orders (38,528 units) represent an unscheduled production backlog.** These are planned orders with BOM and routing assigned, ready for release, but not yet entered into active production. The backlog spans 79 materials. If these represent actual customer demand, the scheduling team should prioritize which to release based on delivery dates. R15 (Schedule Adherence) will provide more detail on on-time vs. late release patterns.

4. **The ACTIVE/RELEASED 30.26% GR rate is misleading -- it reflects in-progress orders, not failures.** Orders in ACTIVE status have partial GR (what has completed so far) against the full planned quantity. The 21,906 partial GR against 72,394 ordered means 30% of the planned volume has been confirmed -- reasonable for in-progress production. However, the skew from old orders means some of this partial GR is from orders that have been partially completed for 1-3 years.

5. **MZ-FG-AU-DB and MZ_VS_FG01 are D100's fastest-flowing products** (negative overruns: -84.7% and -95.3% respectively). Both complete faster than scheduled with 0 scrap. These are benchmarks for manufacturing efficiency in D100 -- identifying what process, operator, or operation design makes these products complete on-time can inform improvement programs for DXY00174100 and MZ_BR_F0001.

6. **163 DISCARDED orders span 44 materials.** The majority (95 NOT_RELEASABLE) are low-risk cancellations of orders that never started. The 68 RELEASED-then-DISCARDED orders represent actual production runs that were terminated -- particularly D500_FG_001 (24 orders, 40 GR before cancellation) and MZ_BR_F0001 (8 orders, 1,224 qty). Root cause for mid-execution cancellation should be documented in the NC system but was not found in R09 NC data -- possible gap in order-level quality event recording.

7. **Scheduled durations in ORDER_V represent resource-hours planning, not elapsed calendar time.** The apparent 284,344% overrun for DXY00174100 is a database artifact of comparing planned machine-hours (163 hrs) against elapsed real-world days (211 days). To get a true cycle time metric (actual processing time, not calendar time), use TIME_LOG_V (R16) which records active work sessions per SFC step rather than order-level calendar spans.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- All QUANTITY_* columns and DURATION_IN_SECONDS are NVARCHAR -- CAST to DECIMAL(18,4) for calculations
- ACTUAL_DURATION_IN_SECONDS = elapsed calendar seconds from ACTUAL_START to ACTUAL_COMPLETION (not pure processing time)
- Use `DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE)` for WIP aging
- G_MATERIAL and similar test/template materials have absurdly large planned quantities -- consider excluding when computing totals

## Related

- [[R15 - Schedule Adherence and On-Time Completion]] -- on-time delivery analysis using SCHEDULED_START vs ACTUAL_START at order and SFC level
- [[R16 - Cycle Time and Throughput by Operation]] -- true processing time per step from TIME_LOG_V (not calendar time)
- [[R10 - Scrap and First Pass Yield by Operation]] -- scrap rates that drive GR rate below 100%
- [[R11 - Rework and Disposition Flow]] -- REPAIR disposition for ACTIVE orders with quality issues
- [[R09 - Nonconformance Pareto and Defect Analysis]] -- NC events linked to specific production orders
- [[00 - Reports Index]]
