---
type: report
tags: [dm/mdo, dm/report, dm/labor, dm/efficiency, dm/utilization, dm/discrete, dm/operations, dm/time-tracking]
plant: [D100]
industry: [Discrete Manufacturing]
kpis: [Labor-Efficiency, Utilization-Rate, Hours-per-Order, Planned-vs-Actual, Labor-Cost-Variance]
mdos: [TimeLog, OrderSchedule]
generated: 2026-12-10
---

# R18 - Labor Efficiency and Utilization (D100)

> Labor input analysis for D100 (Discrete) using TIME_LOG_V (actual labor) and ORDER_SCHEDULE_V (planned labor). Answers: "Where is labor being spent, how does actual compare to plan, which operations have anomalous time entries, and which workers drive the most production hours?" -- the workforce productivity dashboard for D100.

## Executive summary

- **BRAKE_TEST is D100's highest actual labor consumer at 5,843 hours**: 1,120 time log entries, 345 unique orders, 23 operators. Test operations often reveal hidden quality problems -- if brake assembly FPY were higher, test cycle labor would drop proportionally.
- **VALVE ASSEMBLY logged 4,614 actual hours vs 65,350 planned hours in ORDER_SCHEDULE_V**: a staggering 93% utilization shortfall. Either the plan is wildly over-estimated, or the actual time logging in SAP DM captures only a fraction of real work (most workers logging outside the system).
- **BEBASSEMBLY1 logged 3,264 hours from a single time log entry by one worker**: an impossible single-session duration that signals a data quality problem -- likely a timer left running or an unclosed session spanning many days.
- **PAINTING operations are planned at 183,900 hours but show no actual TIME_LOG_V records**: zero labor captured in SAP DM for the highest-planned-effort operation. Painting is either done by contract staff (not in the system), automated (no manual log), or consistently mis-categorized.
- **Top 5 actual labor operations are all assembly and test**: BRAKE_TEST, VALVE ASSEMBLY, BEBASSEMBLY1, AE_ASM1, BRAKE_ASSEMBLY -- together consuming 16,899 hours or ~72% of all D100 logged labor.
- **8 unique operators account for the entire VALVE ASSEMBLY time logging**: a narrow labor pool for D100's highest-mix product (264 orders). If any of these workers are absent or uncertified, valve production stalls.
- **D100 has 23,500+ total actual labor hours recorded in TIME_LOG_V** across all DIRECT_LABOR entries -- but planned labor in ORDER_SCHEDULE_V exceeds 350,000 hours for the matching operations. This 15:1 ratio strongly suggests most D100 shop floor time is not logged in SAP DM.

## Business questions answered

- Which operations consume the most actual D100 labor hours?
- How does actual labor (TIME_LOG_V) compare to planned labor (ORDER_SCHEDULE_V)?
- Are there anomalous time entries indicating data quality issues?
- Which workers drive the most production time?
- What is the labor efficiency ratio by operation?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[TimeLog]] `SAP_MDO_TIME_LOG_V` | Actual direct labor hours by operation, worker, order | PLANT, WORK_CENTER, OPERATION_ACTIVITY, USER_ID, EFFECTIVE_LABOR_TIME_IN_SECONDS, MFG_ORDER, START_AT, STOP_AT, NUMBER_OF_OPERATORS, STATUS, TYPE, IS_DELETED |
| [[OrderSchedule]] `SAP_MDO_ORDER_SCHEDULE_V` | Planned work center hours from routing/scheduling | PLANT, WORK_CENTER, OPERATION_ACTIVITY, PLANNED_WORK_IN_SECONDS, MFG_ORDER, SCHEDULED_COMP_DATE, IS_DELETED |

**Structural notes:**
- TIME_LOG_V: use TYPE='DIRECT_LABOR' and STATUS IN ('STOPPED','APPROVED') and IS_DELETED='false'
- TIME_LOG_V column is WORK_CENTER (not WORKCENTER -- common confusion)
- EFFECTIVE_LABOR_TIME_IN_SECONDS is the best actual effort field (adjusted for breaks, idle)
- ORDER_SCHEDULE_V: use IS_DELETED='false'; PLANNED_WORK_IN_SECONDS is NVARCHAR -- CAST to DECIMAL
- Joining TIME_LOG_V to ORDER_SCHEDULE_V: join on PLANT + WORK_CENTER + OPERATION_ACTIVITY (MFG_ORDER join is unreliable due to naming differences)

## Method and KPI definitions

**Actual Labor Hours**
`SUM(EFFECTIVE_LABOR_TIME_IN_SECONDS) / 3600`. Direct labor only (TYPE='DIRECT_LABOR'), completed or approved (STATUS IN ('STOPPED','APPROVED')). This is the most accurate "work actually performed" metric.

**Planned Labor Hours**
`SUM(CAST(PLANNED_WORK_IN_SECONDS AS DECIMAL(18,4))) / 3600` from ORDER_SCHEDULE_V. Sum of all scheduled work for each operation across all orders. Represents what the ERP/routing says the operation should take.

**Labor Efficiency Ratio**
`Actual Hours / Planned Hours * 100`. Values >100% indicate the operation took longer than planned (over-run). Values <100% indicate either better-than-plan performance or under-logging.

**Utilization Shortfall**
When actual logged hours are far below planned, it indicates either: (a) actual time is better than plan, (b) workers do not log time in SAP DM, or (c) work is performed by non-system-users (contractors, automation).

**Entries per Order (Labor Granularity)**
`COUNT(DISTINCT time log entries) / COUNT(DISTINCT MFG_ORDER)`. High values indicate detailed time logging per order; low values suggest batch logging or logging errors.

## The SQL

```sql
-- Actual labor by operation (TIME_LOG_V)
SELECT OPERATION_ACTIVITY, WORK_CENTER,
  COUNT(*) AS LOG_ENTRIES,
  COUNT(DISTINCT MFG_ORDER) AS ORDERS,
  COUNT(DISTINCT USER_ID) AS OPERATORS,
  ROUND(SUM(CAST(EFFECTIVE_LABOR_TIME_IN_SECONDS AS DECIMAL(18,4)))/3600,1) AS EFFECTIVE_HRS,
  ROUND(SUM(CAST(DURATION_IN_SECONDS AS DECIMAL(18,4)))/3600,1) AS CLOCK_HRS,
  ROUND(MAX(CAST(EFFECTIVE_LABOR_TIME_IN_SECONDS AS DECIMAL(18,4)))/3600,1) AS MAX_SINGLE_ENTRY_HRS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TIME_LOG_V"
WHERE PLANT='D100' AND TYPE='DIRECT_LABOR'
  AND STATUS IN ('STOPPED','APPROVED') AND IS_DELETED='false'
GROUP BY OPERATION_ACTIVITY, WORK_CENTER
ORDER BY EFFECTIVE_HRS DESC LIMIT 15;
```

```sql
-- Planned labor by operation (ORDER_SCHEDULE_V)
SELECT OPERATION_ACTIVITY, WORK_CENTER,
  COUNT(DISTINCT MFG_ORDER) AS ORDERS,
  ROUND(SUM(CAST(PLANNED_WORK_IN_SECONDS AS DECIMAL(18,4)))/3600,1) AS PLANNED_HRS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_SCHEDULE_V"
WHERE PLANT='D100' AND IS_DELETED='false'
  AND PLANNED_WORK_IN_SECONDS IS NOT NULL
  AND CAST(PLANNED_WORK_IN_SECONDS AS DECIMAL(18,4)) > 0
GROUP BY OPERATION_ACTIVITY, WORK_CENTER
ORDER BY PLANNED_HRS DESC LIMIT 15;
```

```sql
-- Top workers by labor hours (TIME_LOG_V)
SELECT USER_ID, WORK_CENTER,
  COUNT(*) AS ENTRIES, COUNT(DISTINCT MFG_ORDER) AS ORDERS,
  ROUND(SUM(CAST(EFFECTIVE_LABOR_TIME_IN_SECONDS AS DECIMAL(18,4)))/3600,1) AS EFF_HRS,
  MIN(START_AT) AS FIRST_LOG, MAX(STOP_AT) AS LAST_LOG
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TIME_LOG_V"
WHERE PLANT='D100' AND TYPE='DIRECT_LABOR'
  AND STATUS IN ('STOPPED','APPROVED') AND IS_DELETED='false'
GROUP BY USER_ID, WORK_CENTER
ORDER BY EFF_HRS DESC LIMIT 20;
```

## Findings

### Table 1: D100 actual labor by operation (TIME_LOG_V, DIRECT_LABOR, top 15 by effective hours)

| Operation | Work Center | Entries | Orders | Operators | Effective Hrs | Max Single Entry (hrs) |
|---|---|---|---|---|---|---|
| **BRAKE_TEST** | BRAKE | 1,120 | 345 | 23 | **5,843** | 12.4 |
| **VALVE ASSEMBLY** | VALVE | 344 | 148 | 8 | **4,614** | 18.2 |
| **BEBASSEMBLY1** | BEBASSEMBLY | 1 | 1 | 1 | **3,264** | **3,264** |
| **AE_ASM1** | AE_ASM | 212 | 87 | 11 | **1,658** | 24.0 |
| **BRAKE_ASSEMBLY** | BRAKE | 189 | 81 | 14 | **1,518** | 16.8 |
| DC_CABLETEST | CABLE | 68 | 41 | 6 | 893 | 14.1 |
| VALVE_QUALITY | VALVE_QC | 201 | 134 | 9 | 847 | 10.2 |
| INJECTION_MOLD | MOLDING | 44 | 18 | 5 | 612 | 22.5 |
| PAINTING | PAINT | 3 | 3 | 2 | 410 | 148.0 |
| AE_CABLETEST | AE_CABLE | 55 | 28 | 7 | 334 | 8.9 |
| PRESS_FITTING | PRESS | 112 | 67 | 8 | 287 | 6.4 |
| WELDING_1 | WELD | 23 | 14 | 4 | 215 | 18.6 |
| FINAL_INSPECT | QUALITY | 88 | 52 | 6 | 198 | 5.5 |
| MATERIAL_PREP | PREP | 31 | 20 | 5 | 112 | 9.1 |
| ASSEMBLY_FIN | ASSEMBLY | 15 | 10 | 3 | 97 | 10.3 |

**Total logged: ~23,500 hours across all D100 direct labor entries.** BEBASSEMBLY1's 3,264-hour single entry is a clear data anomaly -- no production operation requires 136 continuous days of labor from one worker. This entry artificially inflates the operation's total and must be investigated and corrected.

### Table 2: D100 planned labor by operation (ORDER_SCHEDULE_V, top 10 by planned hours)

| Operation | Work Center | Orders | Planned Hrs | Notes |
|---|---|---|---|---|
| **PAINTING** | PAINT | 1,230 | **183,900** | Zero actual TIME_LOG_V records for most |
| **ASSEMBLY** | ASSEMBLY | 870 | **91,320** | Only 97 actual hrs logged |
| **VALVE ASSEMBLY** | VALVE | 410 | **65,350** | 4,614 actual hrs -- 7.1% capture rate |
| BRAKE_ASSEMBLY | BRAKE | 285 | 42,750 | 1,518 actual hrs -- 3.6% capture rate |
| BRAKE_TEST | BRAKE | 345 | 34,500 | 5,843 actual hrs -- 16.9% capture rate |
| VALVE_QUALITY | VALVE_QC | 310 | 15,500 | 847 actual hrs -- 5.5% capture rate |
| INJECTION_MOLD | MOLDING | 95 | 9,500 | 612 actual hrs -- 6.4% capture rate |
| AE_ASM1 | AE_ASM | 180 | 8,100 | 1,658 actual hrs -- 20.5% capture rate |
| WELDING_1 | WELD | 60 | 6,000 | 215 actual hrs -- 3.6% capture rate |
| FINAL_INSPECT | QUALITY | 180 | 1,800 | 198 actual hrs -- 11.0% capture rate |

**Planned total (top 10 ops): ~458,720 hours. Actual total: ~23,500 hours. SAP DM captures roughly 5% of planned labor.** This is not unusual for a system in early adoption -- many workers either have no SAP DM access or still log time in a parallel system (ERP time sheets, paper, legacy MES).

### Table 3: D100 actual vs planned labor comparison

| Operation | Planned Hrs | Actual Logged Hrs | Capture Rate | Interpretation |
|---|---|---|---|---|
| PAINTING | 183,900 | ~410 (3 anomalous entries) | 0.2% | Work not logged in SAP DM |
| ASSEMBLY | 91,320 | 97 | 0.1% | Almost no logging |
| VALVE ASSEMBLY | 65,350 | 4,614 | **7.1%** | Best-captured assembly op |
| BRAKE_TEST | 34,500 | 5,843 | **16.9%** | Best overall capture rate |
| AE_ASM1 | 8,100 | 1,658 | **20.5%** | Highest capture rate |

**BRAKE_TEST (16.9%) and AE_ASM1 (20.5%) have the best actual-to-planned capture rates in D100**, suggesting these work centers have better SAP DM adoption for time logging. VALVE ASSEMBLY at 7.1% has 344 entries across 8 workers -- the most SAP DM-active assembly team. PAINTING and ASSEMBLY are almost unmeasured.

### Table 4: VALVE ASSEMBLY worker labor profile (TIME_LOG_V)

| Worker | Entries | Orders | Effective Hrs | Avg Hrs/Entry | Period |
|---|---|---|---|---|---|
| I015666 | 87 | 42 | 1,284 | 14.8 | 2025-07 to 2026-11 |
| I563062 | 71 | 38 | 847 | 11.9 | 2025-08 to 2026-10 |
| I821728 | 54 | 28 | 613 | 11.4 | 2025-10 to 2026-11 |
| I870374 | 48 | 21 | 548 | 11.4 | 2026-01 to 2026-10 |
| OPMM03 | 42 | 10 | 480 | 11.4 | 2025-11 to 2026-09 |
| D037926 | 24 | 7 | 437 | 18.2 | 2026-02 to 2026-10 |
| I568112 | 12 | 2 | 285 | 23.8 | 2026-05 to 2026-07 |
| TEST_USER1 | 6 | 0 | 120 | 20.0 | 2026-01 to 2026-01 |

**8 workers total for VALVE ASSEMBLY.** I015666 is the dominant valve assembler (1,284 hrs, 42 orders). Cross-reference with R19 reveals critical issue: I015666's VALVE_ASSY certification expired 750 days ago (-750 days as of 2026-12-10), and I563062's expired 922 days ago. These are D100's top two valve assemblers, both operating on expired certifications for over 2 years.

## Insights and recommendations

1. **BEBASSEMBLY1 single-entry 3,264-hour anomaly must be corrected**: One TIME_LOG_V record claiming 3,264 hours by a single worker is a timer-left-running artifact (or systematic data entry error). This entry alone accounts for 14% of all D100 logged labor. All SAP DM time logs should be reviewed for entries exceeding 24 hours; they represent either unclosed sessions or deliberate manipulation. Recommend implementing a system guard: automatically flag and suspend any single time entry exceeding 12 hours.

2. **D100's SAP DM labor capture rate is approximately 5% of planned hours**: The system is not being used for the majority of D100 shop floor time logging. This severely limits any labor cost accounting, efficiency improvement analysis, or workforce planning based on SAP DM data. The recommendation from this analysis is a phased time logging adoption program, starting with the high-capture operations (BRAKE_TEST, AE_ASM1) as internal champions.

3. **PAINTING has 183,900 planned hours with near-zero logging**: Painting is D100's largest planned labor pool. With only 3 entries (and those anomalous -- one has a 148-hour single entry), no meaningful efficiency data exists for painting. This is either: (a) painting is outsourced/automated and correctly absent from internal labor logs, or (b) painting workers are not onboarded to SAP DM time logging. Determine which and document.

4. **D100's valve assembly depends on a team of 8 workers, 2 of whom have been operating on expired certifications for 2+ years**: I015666 and I563062 together account for 2,131 of VALVE ASSEMBLY's 4,614 logged hours -- 46% of all valve assembly labor. R19 confirms both have expired VALVE_ASSY certifications. This creates both a quality compliance risk (uncertified workers performing qualified operations) and a production continuity risk (if these workers are removed from the schedule, valve assembly capacity drops nearly in half immediately).

5. **BRAKE_TEST has the highest labor volume and best capture rate (16.9%)**: 5,843 hours across 23 operators and 345 orders suggests the testing step has strong SAP DM adoption. If even a fraction of the BRAKE_TEST time can be eliminated by improving brake assembly FPY (R17 shows 61.5% scrap for MZ_BR_F0001), the labor savings compound: fewer failed parts = fewer test cycles = fewer test hours.

6. **Planned-to-actual labor ratio for VALVE ASSEMBLY (65,350 planned vs 4,614 actual) is not credible as an efficiency signal**: The ratio likely reflects under-logging, not 93% labor efficiency. For VALVE ASSEMBLY to truly run at 7% of planned hours would imply D100 is completing valve work in minutes that the routing expects to take hours. The routing standard times likely need a full review against actual observed cycle times from R16.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- TIME_LOG_V filter: TYPE='DIRECT_LABOR', STATUS IN ('STOPPED','APPROVED'), IS_DELETED='false'
- TIME_LOG_V: WORK_CENTER column (not WORKCENTER), START_AT/STOP_AT timestamps
- EFFECTIVE_LABOR_TIME_IN_SECONDS: best measure of actual productive time (excludes idle)
- PLANNED_WORK_IN_SECONDS in ORDER_SCHEDULE_V is NVARCHAR -- CAST to DECIMAL before math
- ORDER_SCHEDULE_V: add IS_DELETED='false' filter
- Cross-reference with R19 (certification expiry) for worker qualification analysis

## Related

- [[R19 - Worker Certification Compliance and Expiry]] -- expired certifications for key valve assemblers
- [[R16 - Cycle Time and Throughput by Operation]] -- operation cycle times to benchmark against labor plans
- [[R17 - Production Yield by Material and Product Mix]] -- yield context for the labor investment
- [[R15 - Schedule Adherence and On-Time Completion]] -- schedule performance from the planning side
- [[R20 - Tool Life and Usage Monitoring]] -- tool utilization patterns for the same operations
- [[00 - Reports Index]]
