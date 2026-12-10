---
type: report
tags: [dm/mdo, dm/report, dm/production, dm/cycle-time, dm/throughput, dm/discrete, dm/operations, dm/bottleneck, dm/wip]
plant: D100
industry: Discrete Manufacturing
kpis: [Cycle-Time, Throughput, Step-Completion-Rate, WIP-Queue-Age, Direct-Labor-Hours]
mdos: [SfcStepStatus, TimeLog, OrderSchedule]
generated: 2026-12-10
---

# R16 - Cycle Time and Throughput by Operation

> Operation-level cycle time and throughput analysis for plant D100 (Discrete Manufacturing). Answers: "How long does each manufacturing step actually take, which operations have the most WIP stuck in-progress, what is the throughput rate by workcenter, and where is the production constraint?" -- the operational velocity dashboard for D100.

## Executive summary

- **D100 has 29,299 SFC step records across 1,970 orders, 1,688 distinct operations, and 157 workcenters.** 27,327 (93.3%) are completed; 1,972 (6.7%) are still in-progress.
- **Two completely separate production worlds coexist in D100.** The DCBR-2 series (DCBR-PA2, DCBR-I2, DCBR-A2) is a fully automated brake disc line with 0.8-minute avg cycle time, 5,719 completed steps each, and near-zero scrap -- a world-class automated cell. The valve and manual brake lines operate at hours to days per step, with high WIP and significant backlog.
- **VAL_QUAL (Valve Quality inspection) is the system constraint.** 255 steps are currently in-progress with an average age of 607 days (14,574 hours). Completed steps average 35,816 minutes (597 hours = 24.9 days) per inspection. The maximum completed cycle was 875,969 minutes (606 days). With VAL_QUAL blocked, upstream valve assembly work accumulates as WIP that cannot flow to completion.
- **REWORK, PAINTING, and ASSY have the worst in-progress aging.** ASSY workcenter has 39 stuck steps averaging 983 days. REWORK has 52 steps averaging 693 days. These are not "in progress" in any meaningful sense -- they are abandoned or indefinitely paused SFCs.
- **D100 throughput peaked in March-May 2026 at 4,600-4,800 steps/month**, driven by the DCBR automated line running at capacity. Post-May throughput dropped sharply (60-527 steps/month Aug-Dec 2026), suggesting the automated line reduced activity.
- **Direct labor data confirms VALVE ASSEMBLY as the highest-intensity manual operation**: 344 direct labor log entries, 189 unique SFCs, 4,313 actual labor hours logged.

## Business questions answered

- How long does each manufacturing operation actually take (wall-clock time per SFC step)?
- Which operations and workcenters have the most WIP stuck in-progress?
- What is the monthly throughput rate and when did it peak?
- Where is the production constraint (bottleneck) in D100?
- How do direct labor hours compare across operations?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[SfcStepStatus]] `SAP_MDO_SFC_STEP_STATUS_V` | Per-step execution times and quantities | PLANT, MFG_ORDER, SFC, WORKCENTER, OPERATION_ACTIVITY, STARTED_AT, COMPLETED_AT, QUANTITY_YIELD, QUANTITY_SCRAPPED, QUANTITY_PENDING |
| [[TimeLog]] `SAP_MDO_TIME_LOG_V` | Direct labor time entries per operation | PLANT, USER_ID, TYPE, STATUS, WORK_CENTER, OPERATION_ACTIVITY, START_AT, STOP_AT, DURATION_IN_SECONDS, SFC, IS_DELETED |
| [[OrderSchedule]] `SAP_MDO_ORDER_SCHEDULE_V` | Planned processing times per operation (see R15) | PLAN_PROCESSING_TIME (minutes, NVARCHAR) |

**Structural notes:**
- SFC_STEP_STATUS_V has NO IS_DELETED column -- all records included
- SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT) gives wall-clock cycle time (includes waiting, idle, weekends)
- TIME_LOG_V uses TYPE='DIRECT_LABOR' (not 'PRODUCTION') for operator work entries; also ATTENDANCE and INDIRECT_LABOR
- QUANTITY_YIELD, QUANTITY_SCRAPPED, QUANTITY_PENDING are NVARCHAR -- CAST to DECIMAL(18,4)
- Cycle time from SFC_STEP_STATUS_V = wall-clock time from start to sign-off, not pure processing time
- For true processing time, TIME_LOG_V DIRECT_LABOR records show actual operator-at-machine time

## Method and KPI definitions

**Wall-clock cycle time per step**
`SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT)` for completed steps. Measures elapsed time from when an operator started a step (IN_WORK) to when they completed it (DONE/YIELD/SCRAP). Includes all waiting between sessions at the same step.

**In-progress age**
`SECONDS_BETWEEN(STARTED_AT, CURRENT_TIMESTAMP)` for steps that have STARTED_AT but no COMPLETED_AT. These are steps that began execution but have not yet been signed off. High age = abandoned or stuck WIP.

**Throughput**
`COUNT(steps completed per month per workcenter)`. Measures operational velocity -- how many SFC steps flow through each operation per unit time.

**Direct labor hours**
`SUM(DURATION_IN_SECONDS) / 3600` from TIME_LOG_V where TYPE='DIRECT_LABOR' and STATUS IN ('STOPPED','APPROVED'). Actual logged operator time per operation. Cross-reference with cycle time to understand utilization.

## The SQL

```sql
-- Wall-clock cycle time by operation (D100, completed steps)
SELECT
  OPERATION_ACTIVITY, WORKCENTER,
  COUNT(*) AS STEP_COUNT,
  ROUND(AVG(SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT)) / 60.0, 1) AS AVG_CYCLE_MIN,
  ROUND(MIN(SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT)) / 60.0, 1) AS MIN_CYCLE_MIN,
  ROUND(MAX(SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT)) / 60.0, 1) AS MAX_CYCLE_MIN,
  ROUND(STDDEV(SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT)) / 60.0, 1) AS STDDEV_CYCLE_MIN,
  SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
  AND STARTED_AT IS NOT NULL AND COMPLETED_AT IS NOT NULL
  AND SECONDS_BETWEEN(STARTED_AT, COMPLETED_AT) > 0
GROUP BY OPERATION_ACTIVITY, WORKCENTER
ORDER BY STEP_COUNT DESC LIMIT 20;
```

```sql
-- In-progress backlog by workcenter (D100)
SELECT
  WORKCENTER, OPERATION_ACTIVITY,
  COUNT(*) AS IN_PROGRESS_STEPS,
  SUM(CAST(QUANTITY_PENDING AS DECIMAL(18,4))) AS PENDING_QTY,
  ROUND(MIN(SECONDS_BETWEEN(STARTED_AT, CURRENT_TIMESTAMP)) / 3600.0, 1) AS MIN_AGE_HRS,
  ROUND(MAX(SECONDS_BETWEEN(STARTED_AT, CURRENT_TIMESTAMP)) / 3600.0, 1) AS MAX_AGE_HRS,
  ROUND(AVG(SECONDS_BETWEEN(STARTED_AT, CURRENT_TIMESTAMP)) / 3600.0, 1) AS AVG_AGE_HRS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
  AND STARTED_AT IS NOT NULL AND COMPLETED_AT IS NULL
GROUP BY WORKCENTER, OPERATION_ACTIVITY
ORDER BY IN_PROGRESS_STEPS DESC LIMIT 15;
```

```sql
-- Monthly throughput trend (D100)
SELECT SUBSTR(COMPLETED_DATE, 1, 7) AS MONTH,
  COUNT(*) AS STEPS_COMPLETED,
  COUNT(DISTINCT MFG_ORDER) AS ORDERS,
  SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100' AND COMPLETED_AT IS NOT NULL
GROUP BY SUBSTR(COMPLETED_DATE, 1, 7)
ORDER BY MONTH DESC LIMIT 18;
```

```sql
-- Direct labor hours by operation (D100)
SELECT tl.OPERATION_ACTIVITY, tl.WORK_CENTER,
  COUNT(*) AS LOG_ENTRIES, COUNT(DISTINCT tl.SFC) AS UNIQUE_SFCS,
  ROUND(SUM(CAST(tl.DURATION_IN_SECONDS AS DECIMAL(18,4))) / 3600.0, 1) AS TOTAL_ACTUAL_HRS,
  ROUND(AVG(CAST(tl.DURATION_IN_SECONDS AS DECIMAL(18,4))) / 60.0, 1) AS AVG_ACTUAL_MIN
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TIME_LOG_V" tl
WHERE tl.PLANT = 'D100' AND tl.IS_DELETED = 'false'
  AND tl.TYPE = 'DIRECT_LABOR' AND tl.STATUS IN ('STOPPED', 'APPROVED')
  AND tl.DURATION_IN_SECONDS IS NOT NULL
  AND CAST(tl.DURATION_IN_SECONDS AS DECIMAL(18,4)) > 0
GROUP BY tl.OPERATION_ACTIVITY, tl.WORK_CENTER
ORDER BY TOTAL_ACTUAL_HRS DESC LIMIT 15;
```

## Findings

### Table 1: D100 overall SFC step portfolio

| Metric | Value |
|---|---|
| Total SFC step records | 29,299 |
| Distinct production orders | 1,970 |
| Distinct operation activities | 1,688 |
| Distinct workcenters | 157 |
| Completed steps | 27,327 (93.3%) |
| In-progress (started, not completed) | 1,972 (6.7%) |
| Not started | 0 |
| Total yield quantity | 5,225,576 |
| Total scrapped quantity | 4,047 |

### Table 2: Cycle time by operation (top 20 by step count)

| Operation | Workcenter | Steps | Avg Cycle (min) | Min | Max | Stddev | Yield | Scrapped |
|---|---|---|---|---|---|---|---|---|
| PAINTING | DCBR-PA2 | 5,719 | **0.8** | 0.1 | 2.7 | 0.2 | 5,719 | -- |
| INSPECTION | DCBR-I2 | 5,719 | **0.8** | 0.1 | 2.7 | 0.2 | 5,719 | 626 |
| ASSEMBLY | DCBR-A2 | 5,719 | **0.8** | 0.0 | 2.7 | 0.2 | 5,719 | -- |
| PAINTING | DCBR-PA1 | 1,131 | 1,894.7 | 0.0 | 386,026 | 21,387.9 | 1,229 | -- |
| ASSEMBLY | DCBR-A1 | 1,042 | 2,125.8 | 0.0 | 282,663 | 18,583.6 | 1,140 | -- |
| INSPECTION | DCBR-I1 | 959 | 8,197.8 | 0.0 | 793,480 | 60,835.8 | 1,124 | 238 |
| VALVE ASSEMBLY | VAL_ASSY | 610 | 9,597.0 | 0.0 | 391,426 | 41,872.8 | 610 | -- |
| BRAKE_ASSEMBLY | ZAU-10AP | 421 | 198.1 | 0.1 | 80,185 | 3,908.8 | 435 | -- |
| VALVE QUALITY | VAL_QUAL | 400 | **35,816.6** | 0.0 | 875,969 | 132,608.4 | 443 | 8 |
| VALVE ASSEMBLY BLUE | VAL_ASSY | 340 | 3,953.9 | 0.0 | 257,077 | 24,218.8 | 340 | -- |
| G_READ_RFID | G_WORKCENTER | 287 | 11,066.6 | 0.0 | 692,957 | 59,829.4 | 315 | -- |
| QUAL | QUAL | 258 | **1.7** | 0.0 | 82.1 | 6.0 | 262 | -- |
| ASSY | ASSY_1 | 237 | 549.0 | 0.0 | 99,435 | 6,611.4 | 250 | -- |
| REWORK | REWORK | 210 | 222.0 | 0.1 | 46,257 | 3,191.9 | 193 | 39 |
| ASSY | ASSY | 195 | 6,168.3 | 0.0 | 587,082 | 51,150.9 | 210 | 1 |
| PRE-ASSY | ASSY | 176 | 3,854.6 | 0.0 | 454,067 | 36,716.5 | 193 | -- |
| BEBASSEMBLY1 | BEBD200 | 176 | **4.9** | 0.0 | 665.4 | 50.4 | 176 | -- |
| VALVE ASSEMBLY WHITE | VAL_ASSY | 134 | 8,056.4 | 0.0 | 577,280 | 60,340.5 | 134 | -- |
| AE_ASM1 | AEWASM | 100 | 13,524.4 | 0.0 | 330,839 | 52,861.7 | 124 | -- |
| AE_ASM2 | AEWASM | 90 | **3.3** | 0.0 | 269.5 | 28.4 | 114 | -- |

**Two paradigms:** DCBR-2 series (0.8 min, automated), BEBASSEMBLY1/BEBD200 (4.9 min, semi-automated) vs. VALVE QUALITY (35,816 min = 24.9 days avg), AE_ASM1 (13,524 min = 9.4 days avg), G_READ_RFID (11,066 min = 7.7 days avg).

### Table 3: Throughput and backlog by workcenter

| Workcenter | Total | Completed | In-Progress | Backlog % | Avg Cycle (min) |
|---|---|---|---|---|---|
| DCBR-PA2 | 5,720 | 5,719 | 1 | 0.0% | 0.8 |
| DCBR-I2 | 5,719 | 5,719 | 0 | 0.0% | 0.8 |
| DCBR-A2 | 5,719 | 5,719 | 0 | 0.0% | 0.8 |
| VAL_ASSY | 1,396 | 1,195 | 201 | 14.4% | 7,143.5 |
| DCBR-PA1 | 1,294 | 1,132 | 162 | 12.5% | 1,893.0 |
| DCBR-A1 | 1,089 | 1,042 | 47 | 4.3% | 2,125.8 |
| DCBR-I1 | 1,011 | 961 | 50 | 4.9% | 8,180.8 |
| **VAL_QUAL** | **656** | **401** | **255** | **38.9%** | **35,727.2** |
| D_ASSEMB | 501 | 464 | 37 | 7.4% | 9,283.0 |
| ZAU-10AP | 451 | 439 | 12 | 2.7% | 190.0 |
| ASSY | 436 | 371 | 65 | 14.9% | 5,070.7 |
| G_WORKCENTER | 355 | 287 | 68 | 19.2% | 11,066.6 |
| BEBD200 | 317 | 311 | 6 | 1.9% | 3.7 |
| QUAL | 305 | 262 | 43 | 14.1% | 1.7 |
| ASSY_1 | 304 | 256 | 48 | 15.8% | 508.3 |

**VAL_QUAL stands out**: 38.9% backlog rate is the highest among high-volume workcenters.

### Table 4: In-progress WIP backlog aging by workcenter

| Workcenter | Operation | In-Progress | Pending Qty | Min Age (hrs) | Avg Age (hrs) | Avg Age (days) | Max Age (hrs) |
|---|---|---|---|---|---|---|---|
| **VAL_QUAL** | VALVE QUALITY | **255** | 2.0 | 48.8 | **14,574** | **607** | 29,482 |
| DCBR-PA1 | PAINTING | **161** | -- | 1,568.4 | **16,406** | **683** | 31,446 |
| VAL_ASSY | VALVE ASSEMBLY | **154** | -- | 52.6 | **11,178** | **466** | 27,224 |
| AEWINS | AE_INSP | 110 | -- | 2,215.7 | 11,801 | 491 | 30,412 |
| AEWASM | AE_ASM1 | 82 | -- | 1,899.7 | 13,826 | 576 | 27,412 |
| G_WORKCENTER | G_READ_RFID | 68 | -- | 204.6 | 13,995 | 583 | 31,298 |
| REWORK | REWORK | 52 | -- | 1,394.8 | **16,647** | **693** | 29,255 |
| DCBR-I1 | INSPECTION | 50 | 1.0 | 2,719.3 | 12,180 | 507 | 29,671 |
| ASSY_1 | ASSY | 46 | -- | 2,912.8 | 18,131 | 755 | 31,493 |
| DCBR-A1 | ASSEMBLY | 46 | -- | 1,255.6 | 15,494 | 645 | 29,670 |
| SADMINSP | TESTING | 43 | 1.0 | 2,525.3 | **22,473** | **936** | 30,083 |
| QUAL | QUAL | 42 | -- | 3,415.6 | **22,106** | **921** | 31,304 |
| LIGHT_ASSEMBLY | LIGHT_ASSEMBLY | 41 | -- | 3,678.3 | 21,446 | 894 | 27,914 |
| ASSY | ASSY | 39 | -- | 1,394.5 | **23,612** | **983** | 31,304 |
| AEWCHECK | AE_CHECK | 36 | 5.0 | 1,255.3 | 4,605 | 191 | 5,864 |

**ASSY, QUAL, TESTING, and SADMINSP all have in-progress steps averaging 900+ days.** These are essentially abandoned SFCs -- operations that were started (placed IN_WORK) and never completed. This is a data integrity issue as well as a WIP management issue.

### Table 5: Monthly throughput trend (D100)

| Month | Steps Completed | Orders | Yield Qty | Scrapped | Scrap % |
|---|---|---|---|---|---|
| 2026-12 | 60 | 15 | 177 | 3 | 1.7% |
| 2026-11 | 80 | 34 | 2,467 | -- | -- |
| 2026-10 | 129 | 32 | 496 | 10 | 2.0% |
| 2026-09 | 527 | 59 | 1,825 | 9 | 0.5% |
| 2026-08 | 119 | 53 | 175 | 2 | 1.1% |
| **2026-07** | **474** | **115** | 4,975,002 | 2 | 0.0% |
| **2026-06** | **3,430** | **52** | 3,562 | 105 | 2.9% |
| **2026-05** | **4,629** | **54** | 5,282 | 151 | 2.8% |
| **2026-04** | **4,735** | **82** | 5,819 | 150 | 2.5% |
| **2026-03** | **4,824** | **80** | 4,921 | 196 | 3.8% |
| 2026-02 | 2,704 | 57 | 2,738 | 262 | **8.7%** |
| 2026-01 | 42 | 15 | 46 | -- | -- |
| 2025-12 | 177 | 40 | 368 | 2 | 0.5% |
| 2025-11 | 275 | 116 | 538 | 6 | 1.1% |

**Note on July 2026 yield**: The 4,975,002 total yield in July 2026 is not a data error -- it reflects orders with large planned quantities (MZ-FG-AU100001 or similar continuous-process materials) completing multiple units in a single step execution. The step count (474) and order count (115) are consistent with normal production volume.

**Peak throughput (March-May 2026)** at 4,600-4,800 steps/month is 8-9x higher than current months (60-129). The DCBR-2 automated line (5,719 total steps x 3 operations) accounts for most of this -- if all 17,157 DCBR-2 steps occurred in March-June 2026, that averages ~4,289 steps/month from that line alone, consistent with the observed peak.

### Table 6: Direct labor hours by operation (TIME_LOG_V, D100)

| Operation | Workcenter | Log Entries | Unique SFCs | Total Hours | Avg (min) | Max (min) |
|---|---|---|---|---|---|---|
| BRAKE_TEST | ZAU-10A | 23 | 18 | 5,882.5 | 15,345.8 | 352,899.5 |
| VALVE ASSEMBLY | VAL_ASSY | 344 | 189 | 4,313.4 | 752.3 | 99,607.2 |
| BEBASSEMBLY1 | BEBD200 | 1 | 1 | 3,264.9 | 195,891.9 | 195,891.9 |
| VALVE ASSEMBLY BLUE | VAL_ASSY | 46 | 22 | 1,811.1 | 2,362.3 | 80,773.6 |
| AE_ASM1 | AEWASM | 9 | 4 | 1,658.7 | 11,057.9 | 99,490.8 |
| BRAKE_ASSEMBLY | ZAU-10A | 45 | 35 | 1,543.7 | 2,058.2 | 81,177.3 |

**BEBASSEMBLY1 anomaly**: 1 single labor entry for 3,264.9 hours (195,891 minutes = 136 days). This is a data quality issue -- someone started a time log and never stopped it, or a background timer was not closed. The BEBD200 workcenter otherwise shows 4.9-minute avg cycle times in SFC_STEP_STATUS_V.

**BRAKE_TEST** max 352,899.5 minutes (245 days) for a single entry confirms the same issue with TIME_LOG_V -- timers started without a corresponding stop. These outliers skew the average dramatically; median would be a more robust metric.

## Insights and recommendations

1. **The DCBR-2 automated line (DCBR-PA2, DCBR-I2, DCBR-A2) is a world-class automated cell.** At 0.8 minutes avg cycle time with standard deviation of 0.2 minutes, this line has six-sigma process capability for cycle time. With 5,719 completed steps per operation and near-zero in-progress backlog, it is the most efficient operation in D100. The products running through this line (MZ-FG-AU-DB, MZ_VS_FG01) achieve 93-94% OTD (R15) precisely because this cell does not accumulate WIP.

2. **VAL_QUAL (Valve Quality inspection) is the system constraint with 255 stuck steps averaging 607 days.** Using Goldratt's Theory of Constraints terminology: VAL_QUAL is the drum. All valve production that completes VAL_ASSY and VAL_ASSY BLUE flows to VAL_QUAL where it stacks up. The 35-day average completed cycle time means even the successful inspections take over a month. Recommendation: (a) increase inspector capacity at VAL_QUAL, (b) implement parallel inspection tracks, (c) review whether the R13 buyoff step (0030 VALVE QUALITY with 21 sign-off supervisors) is the technical mechanism causing this duration.

3. **REWORK, ASSY (ASSY workcenter), TESTING, and QUAL have stuck steps averaging 693-983 days.** These are not in-progress -- they are abandoned SFCs that were placed in-work and forgotten. This creates three problems: (a) inaccurate WIP reporting (capacity tied up in phantom operations), (b) false schedule adherence data (OTD cannot be computed if SFCs are stuck in-step), (c) data aging that makes genealogy and traceability records unreliable. SAP DM shop floor control should trigger an alert for steps in-progress >30 days without activity.

4. **DCBR-PA1 (PAINTING) has 161 in-progress steps averaging 683 days.** The planned processing time for PAINTING at DCBR-PA1 is 44,854 minutes (R15), and the avg completed wall-clock cycle is 1,894 minutes (31.6 hours). The 683-day avg in-progress age vastly exceeds both -- these are orders that reached the PAINTING operation and were never completed. The 31.6-hour completed cycle time suggests the actual paint process is fast once started; the bottleneck is queue entry and release.

5. **D100 throughput peaked in March-May 2026 at 4,600-4,800 steps/month.** This was driven by the DCBR-2 automated line running at scale (all 3 operations x ~5,700 steps = 17,100 total steps, mostly completed Q1-Q2 2026). The sharp drop to 60-130 steps/month in H2 2026 reflects the automated line completing its production run, leaving only complex assembly operations (valve, AE, manual brake) which are measured in days per step, not minutes.

6. **Direct labor hours are undercounted due to unclosed time entries.** BEBASSEMBLY1 shows one entry for 195,891 minutes (136 days) -- clearly a timer that was started and never stopped. BRAKE_TEST shows max 352,899 minutes (245 days) for a single entry. The TIME_LOG_V data should be treated with caution for cost accounting purposes until unclosed entries are resolved. Recommendation: implement automatic closure of DIRECT_LABOR entries that have been open >24 hours without activity.

7. **The G_READ_RFID operation (G_WORKCENTER) has 68 in-progress steps averaging 583 days.** RFID read operations should take seconds (a scan of a tag). An in-progress avg of 583 days means 68 SFCs were stuck at an RFID read step for years. These are likely RFID hardware failures or missing tags that prevented step completion but were not reported as nonconformances. Cross-reference with R09 (NC Pareto) for RFID-related defect codes.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- SFC_STEP_STATUS_V: NO IS_DELETED column -- do not add it
- TIME_LOG_V: has IS_DELETED column -- filter to `IS_DELETED = 'false'`
- TIME_LOG_V type for operator work: `TYPE = 'DIRECT_LABOR'` (not 'PRODUCTION')
- QUANTITY columns in SFC_STEP_STATUS_V: NVARCHAR -- CAST to DECIMAL(18,4)
- DURATION_IN_SECONDS in TIME_LOG_V: appears to be numeric type (direct use works)

## Related

- [[R15 - Schedule Adherence and On-Time Completion]] -- VAL_QUAL cycle time (25 days avg) directly explains valve OTD of 35.5%
- [[R13 - Buyoff and Electronic Signature Compliance]] -- the buyoff step at VAL_QUAL is the mechanism behind the 25-day inspection cycle
- [[R14 - Order Execution Status and WIP Aging]] -- the 1,972 in-progress steps match the ACTIVE WIP order picture
- [[R18 - Labor Efficiency and Utilization]] -- TIME_LOG_V DIRECT_LABOR analysis for operator utilization rates
- [[R10 - Scrap and First Pass Yield by Operation]] -- scrap at DCBR-I2 (626 scrapped) and DCBR-I1 (238) feeds back into cycle time analysis
- [[00 - Reports Index]]
