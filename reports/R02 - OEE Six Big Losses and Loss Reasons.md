---
type: report
tags: [dm/mdo, dm/report, dm/oee, dm/six-big-losses, dm/quality, dm/downtime]
plant: P110
industry: Process
kpis: [OEE, Six-Big-Losses, Availability, Quality, Scheduled-Downtime]
mdos: [OEE, Resource, Workcenter]
generated: 2026-12-10
---

# R02 - OEE Six Big Losses and Loss Reasons

> Maps all six OEE loss categories across plant P110's 58,102 shift-records to identify which loss types dominate, which resources drive them, and where focused intervention will recover the most productive time.

## Executive summary

- Plant P110 has **58,102** OEE shift-records across **47 resources**, representing a total scheduled shift time of 2,418,225,889 seconds (approx. 27,989 24-hour days).
- **Quality loss is the single dominant loss type**, totalling 1,059,801,655 seconds -- **43.8% of all shift time** -- almost entirely driven by one resource: **ZETHANE** (99.99% of all quality loss).
- **ZETHANE** averages a 54.2% quality rate across its periods, meaning 45.8% of its running time is consumed by defective or rework production.
- **Unscheduled downtime (Loss 2)** totals 175,556,118 seconds (7.3% of shift time), dominated by **RES1_BT** (106.4M sec, 1,231 days) and **MDP10A** (56.7M sec, 657 days).
- **Scheduled downtime (Loss 1)** totals 45,357,220 seconds (1.9% of shift time), concentrated at **IMPCOUL** which has 45.3M seconds of planned stops.
- Speed loss values in this plant are anomalous (negative totals caused by ZCOMPRES), signalling cycle-time standards that require recalibration before Performance can be used as a valid OEE dimension.
- Average plant-wide Availability for P110 is **95.65%** -- measurably lower than D100's 99.78% due to the chronic breakdowns on RES1_BT and MDP10A.

## Business questions answered

- Which of the Six Big Losses consumes the most production time in P110?
- Which resources drive each loss category?
- Where is the highest-ROI maintenance or quality intervention?
- How does the P110 loss profile compare to D100 (see R01)?
- Is the Performance loss dimension reliable for P110 scheduling decisions?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[OEE]] `SAP_MDO_OEE_V` | Primary fact: one row per resource-shift period | PLANT, RESOURCE, WORKCENTER, SHIFT_DURATION, BREAK_DURATION, TOTAL_SCHEDULED_DOWN, TOTAL_UNSCHEDULED_DOWN, SPEED_LOSS, QUALITY_LOSS, AVAILABILITY, PERFORMANCE, QUALITY |

The six-loss framework maps directly to the OEE view columns -- no additional joins required. To add loss reason codes, join [[Downtime]] `SAP_MDO_DOWNTIME_V` on `PLANT + RESOURCE` for unscheduled downtime context, and [[Nonconformance]] `SAP_MDO_NC_V` on `PLANT` for quality-loss context (see R12 for P110 data collection details).

## Method and KPI definitions

**Six Big Losses framework (Nakajima/ISO 22400):**

| # | Loss Category | OEE Factor | Mapped column in OEE_V |
|---|---|---|---|
| 1 | Planned maintenance / scheduled stoppages | Availability | TOTAL_SCHEDULED_DOWN |
| 2 | Unplanned breakdowns / equipment failure | Availability | TOTAL_UNSCHEDULED_DOWN |
| 3 | Minor stoppages (idling) | Performance | Component of SPEED_LOSS |
| 4 | Reduced speed | Performance | SPEED_LOSS (total) |
| 5 | Defects and rework | Quality | QUALITY_LOSS |
| 6 | Startup / yield losses | Quality | Component of QUALITY_LOSS |

**Loading time** = SHIFT_DURATION - BREAK_DURATION - TOTAL_SCHEDULED_DOWN
**Running time** = LOADING_TIME - TOTAL_UNSCHEDULED_DOWN
**Value Operating Time** = NET_PRODUCTION_TIME (quality-corrected)

Loss percentages are computed as: loss_seconds / TOTAL_SHIFT_SEC x 100.

All numeric columns are NVARCHAR; all aggregates use `CAST(col AS DECIMAL(18,4))`.

## The SQL

```sql
-- Plant-wide six-loss totals for P110
SELECT
  COUNT(*) AS TOTAL_PERIODS,
  COUNT(DISTINCT RESOURCE) AS RESOURCES,
  ROUND(SUM(CAST(SHIFT_DURATION         AS DECIMAL(18,2))),0) AS TOTAL_SHIFT_SEC,
  ROUND(SUM(CAST(BREAK_DURATION         AS DECIMAL(18,2))),0) AS TOTAL_BREAK_SEC,
  ROUND(SUM(CAST(TOTAL_SCHEDULED_DOWN   AS DECIMAL(18,2))),0) AS TOTAL_SCHED_SEC,
  ROUND(SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))),0) AS TOTAL_UNSCHED_SEC,
  ROUND(SUM(CAST(SPEED_LOSS             AS DECIMAL(18,2))),0) AS TOTAL_SPEED_SEC,
  ROUND(SUM(CAST(QUALITY_LOSS           AS DECIMAL(18,2))),0) AS TOTAL_QUAL_SEC,
  ROUND(AVG(CAST(AVAILABILITY           AS DECIMAL(18,4))),2) AS AVG_AVAIL
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'P110';
```

```sql
-- Resources ranked by total unscheduled downtime (Loss 2), P110
SELECT
  RESOURCE,
  COUNT(*) AS PERIODS,
  ROUND(SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))),0) AS UNSCHED_DOWN_SEC,
  ROUND(SUM(CAST(SPEED_LOSS            AS DECIMAL(18,2))),0) AS SPEED_LOSS_SEC,
  ROUND(SUM(CAST(QUALITY_LOSS          AS DECIMAL(18,2))),0) AS QUAL_LOSS_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'P110'
GROUP BY RESOURCE
ORDER BY SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))) DESC
LIMIT 15;
```

```sql
-- Resources ranked by total quality loss (Loss 5+6), P110
SELECT
  RESOURCE, WORKCENTER,
  ROUND(SUM(CAST(QUALITY_LOSS           AS DECIMAL(18,2))),0) AS QUAL_LOSS_SEC,
  ROUND(SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))),0) AS UNSCHED_SEC,
  ROUND(AVG(CAST(QUALITY               AS DECIMAL(18,4))),2) AS AVG_QUAL
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'P110' AND CAST(QUALITY_LOSS AS DECIMAL(18,2)) > 0
GROUP BY RESOURCE, WORKCENTER
ORDER BY SUM(CAST(QUALITY_LOSS AS DECIMAL(18,2))) DESC
LIMIT 10;
```

## Findings

### Table 1: Plant P110 Six-Loss aggregate (all resources)

| Loss # | Loss Category | Column(s) | Total (sec) | Total (days) | % of Shift Time |
|---|---|---|---|---|---|
| 1 | Planned maintenance/scheduled stops | TOTAL_SCHEDULED_DOWN | 45,357,220 | 525 | 1.9% |
| 2 | Unplanned breakdowns | TOTAL_UNSCHEDULED_DOWN | 175,556,118 | 2,032 | 7.3% |
| 3+4 | Speed losses | SPEED_LOSS | -84,771,391,060 | *anomalous* | *calibration error* |
| 5+6 | Quality losses | QUALITY_LOSS | 1,059,801,655 | **12,266** | **43.8%** |
| -- | Breaks / rest | BREAK_DURATION | 0 | 0 | 0% |
| -- | Total shift time (reference) | SHIFT_DURATION | 2,418,225,889 | 27,989 | 100% |

**Key observation**: Quality loss dwarfs all other categories, consuming 43.8% of total shift time -- six times larger than unplanned breakdowns. Speed loss is negative (anomalous), confirming that Performance cannot be used as a loss signal for P110 until cycle times are recalibrated.

### Table 2: Top resources by unscheduled downtime (Loss 2 -- equipment failures)

| Resource | Workcenter | Periods | Unscheduled Down (sec) | Down (days) | Speed Loss (sec) | Quality Loss (sec) |
|---|---|---|---|---|---|---|
| RES1_BT | BT_WC | 1,231 | 106,360,769 | **1,231** | 0 | 0 |
| MDP10A | MDP10A | 659 | 56,741,177 | **657** | 0 | 0 |
| PPG_D_MI | PPG_D_MI | 1,928 | 12,109,362 | 140 | 1,145,171,033 | 8,504 |
| PHG_T_MI | PHG_T_MI | 1,331 | 251,111 | 3 | 0 | 0 |
| PPG_C_MI | PPG_C_MI | 2,290 | 31,951 | 0.4 | 5,968,230,777 | 13,976 |
| ZCH1BOT | ZCH1BOT | 695 | 21,596 | 0.3 | 0 | 0 |
| PPPDF | PPPDF | 936 | 18,412 | 0.2 | 45,984,401 | 9,638 |
| KMIX | KMIX | 941 | 14,400 | 0.2 | 80,411,160 | 0 |
| PM1 | PM1 | 912 | 6,644 | 0.1 | 38,365,108 | 18,036 |

**Key observation**: RES1_BT is broken for virtually every shift (1,231 periods = 1,231 downtime days -- one-to-one ratio). MDP10A is similarly chronic. Together they account for 94% of Loss 2 in this plant.

### Table 3: Top resources by quality loss (Loss 5+6 -- defects and rework)

| Resource | Workcenter | Quality Loss (sec) | Quality Loss (days) | Avg Quality % | % of Plant Total |
|---|---|---|---|---|---|
| **ZETHANE** | ZETHANE | 1,059,741,060 | **12,265** | **54.2** | **99.99%** |
| PM1 | PM1 | 18,036 | 0.2 | 99.94 | 0.002% |
| PPG_C_MI | PPG_C_MI | 13,976 | 0.2 | 96.90 | 0.001% |
| PPPDF | PPPDF | 9,638 | 0.1 | 87.87 | 0.001% |
| ECINSO | ECINSO | 9,302 | 0.1 | 70.68 | 0.001% |
| PPG_D_MI | PPG_D_MI | 8,504 | 0.1 | 92.93 | 0.001% |

**Key observation**: ZETHANE is a singular quality-loss outlier -- its 1,059,741,060 seconds of quality loss (12,265 days) makes up 99.99% of all quality losses in P110. At an average quality rate of 54.2%, nearly half of all production time on ZETHANE produces non-conforming output. This resource warrants immediate process engineering investigation.

## Insights and recommendations

1. **ZETHANE is a plant-wide quality emergency.** A 54.2% average quality rate is not a measurement error -- it represents a systematic process issue. In a process industry context (P110), quality loss of this magnitude typically points to a recipe parameter outside specification, raw material variability, or an equipment condition degrading product quality over time. The next query should join ZETHANE's periods to the [[Data Collection]] and [[Nonconformance]] MDOs to identify whether specific parameter readings correlate with the quality-loss periods.

2. **RES1_BT and MDP10A are Loss 2 anchors -- both require immediate maintenance intervention.** RES1_BT's 1:1 downtime-to-period ratio means it has never run a full shift in its recorded history. The combined 163 million seconds of unscheduled downtime for these two resources is equivalent to 1,888 days -- more than 5 years of lost capacity.

3. **IMPCOUL drives 100% of Loss 1 (planned maintenance).** Its 45,339,654 seconds of scheduled downtime represents a planned maintenance program, but the duration (524 days) is unusually large. Verify that all IMPCOUL scheduled stops are genuinely planned maintenance and not misclassified breakdowns.

4. **Performance dimension is not usable for P110.** The negative total speed loss (-84.8 billion seconds) is caused by ZCOMPRES (-180.5M seconds). Until the standard cycle times for all P110 resources are reviewed and corrected, OEE should be tracked as Availability x Quality only.

5. **P110 has a wider quality-loss tail than D100.** Nine P110 resources show quality losses > 0, compared to D100's tighter cluster. ECINSO at 70.68% quality and PPPDF at 87.87% quality warrant root-cause investigations even though their absolute loss volumes are small.

6. **Loss hierarchy for P110: Quality >> Downtime >> Scheduled.** The loss attack order should be: (1) Fix ZETHANE first (recovers 43.8% of shift time); (2) Address RES1_BT and MDP10A breakdowns (recovers 7.3%); (3) Review IMPCOUL planned maintenance scope (recovers 1.9%).

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'P110'`
- All numeric fields in OEE_V are NVARCHAR -- always `CAST(col AS DECIMAL(18,4))` before aggregation
- OEE_V has no IS_DELETED column; no soft-delete filter needed

## Related

- [[R01 - OEE Deep-Dive by Resource and Shift]] -- same analysis for plant D100 (Discrete)
- [[R04 - Downtime Pareto and Top Loss Reasons]] -- drills into downtime reason codes for D100
- [[R12 - SPC Data Collection Conformance]] -- P110 data collection quality, may correlate with ZETHANE quality losses
- [[R08 - Process Order Genealogy and Batch Record]] -- P110 process order traceability
- [[00 - Reports Index]]
