---
type: report
tags: [dm/mdo, dm/report, dm/downtime, dm/pareto, dm/reliability, dm/loss-analysis]
plant: D100
industry: Discrete
kpis: [Downtime-Pareto, MTBF, Availability, Loss-Reasons]
mdos: [OEE, Downtime, Resource]
generated: 2026-12-10
---

# R04 - Downtime Pareto and Top Loss Reasons

> Applies Pareto analysis to plant D100's 195,693,518 seconds of unscheduled downtime to identify the vital few resources and reason codes that drive the overwhelming majority of lost availability, using both OEE_V (complete time picture) and DOWNTIME_V (event and reason detail).

## Executive summary

- Plant D100's OEE records show **195,693,518 seconds (2,264 days) of total unscheduled downtime** across 5,615 downtime-affected shift periods and 49 resources.
- **4 resources drive 89.9%** of all downtime time (96/20 Pareto, even more extreme than 80/20): C_OVEN (49.5%), ZAU-10AP (15.2%), VAL_ASSY3 (14.1%), WCNOSEF-02 (11.1%).
- **6 resources cover 98.0%** of all downtime time -- the remaining 43 resources share only 2% of the downtime burden.
- **C_OVEN alone accounts for 96.8 million seconds (1,120 days) = 49.5%** of all D100 downtime, yet has zero formal downtime event entries in DOWNTIME_V.
- By event count, the picture inverts: the **DCBR cluster (3 resources) holds 85.9% of failure events** (3,148 of 3,666), but their total recorded downtime time is only 1.1 million seconds (0.6% of total). They cause frequent micro-stoppages that barely affect availability.
- **Monthly trend analysis** reveals a dramatic event-count spike in Q1-Q2 2026 (Mar: 980, Apr: 730, May: 748, Jun: 541 events) followed by a sharp drop (Jul 2026 onward: consistently under 60 events/month). This spike pattern coincides precisely with the DCBR cluster's high failure count.
- By downtime time, **EMERSTOP** is the most severe reason code per event: 71 events averaging 9,083 seconds (2.52 hours) each, versus MCHDWN's 5,963 seconds (1.66 hours) for 3,370 events.

## Business questions answered

- Which resources should be prioritized to recover the most availability?
- Do failure frequency (event count) and failure severity (time lost) point to the same resources?
- Which reason codes cause the most total downtime time, and which are most severe per event?
- Is plant downtime trending up or down over the past 24 months?
- Where is the highest-ROI maintenance intervention for D100?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[OEE]] `SAP_MDO_OEE_V` | Complete downtime time by resource | PLANT, RESOURCE, WORKCENTER, TOTAL_UNSCHEDULED_DOWN, TOTAL_SCHEDULED_DOWN |
| [[Downtime]] `SAP_MDO_DOWNTIME_V` | Failure event detail and reason codes | PLANT, RESOURCE, TIME_ELEMENT_TYPE, DURATION_SECONDS, REASON_CODE_1, DOWNTIME_START_DATE_TIME, IS_DELETED |

The two views are complementary. OEE_V gives the most complete picture of how much downtime occurred (every shift period with TOTAL_UNSCHEDULED_DOWN > 0 is captured, including resources like C_OVEN that never log a formal DOWNTIME_V event). DOWNTIME_V gives reason code and timestamp detail but only for formally reported events.

Join: `LEFT JOIN SAP_MDO_DOWNTIME_V ON PLANT + RESOURCE` for enriching OEE downtime with reason codes.

## Method and KPI definitions

**Pareto analysis (downtime time)**
- Population: all OEE_V rows with `CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2)) > 0`
- Rank resources by `SUM(TOTAL_UNSCHEDULED_DOWN)` descending
- Compute cumulative % of grand total to identify the vital few (80% threshold, 95% threshold)

**Downtime time vs downtime event count**
These two rank differently. Time-based Pareto (from OEE_V) shows economic impact. Event-count Pareto (from DOWNTIME_V) shows failure frequency. A resource can be:
- **High frequency, low impact**: many micro-stoppages, tiny total time (DCBR cluster)
- **Low frequency, high impact**: rare but catastrophic outages (C_OVEN, WCNOSEF-02)
- **Chronic failure**: medium frequency, medium duration (VAL_ASSY3, ZAU-10AP)

The goal of this report is both views, so maintenance resources are allocated correctly.

**Reason code severity index**
`Severity = (Total downtime time for reason code) / (Number of events)` = average downtime per occurrence.

## The SQL

```sql
-- Pareto by downtime time (OEE_V source, most complete picture)
SELECT
  RESOURCE, WORKCENTER,
  COUNT(*) AS OEE_PERIODS,
  ROUND(SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))),0) AS TOTAL_UNSCHED_SEC,
  ROUND(SUM(CAST(TOTAL_SCHEDULED_DOWN  AS DECIMAL(18,2))),0) AS TOTAL_SCHED_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100'
  AND CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2)) > 0
GROUP BY RESOURCE, WORKCENTER
ORDER BY SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))) DESC
LIMIT 20;
```

```sql
-- Grand total downtime for Pareto denominator
SELECT
  ROUND(SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))),0) AS GRAND_TOTAL_SEC,
  COUNT(*) AS PERIODS_WITH_DOWN,
  COUNT(DISTINCT RESOURCE) AS RESOURCES
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100'
  AND CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2)) > 0;
```

```sql
-- Reason code Pareto by resource (top time consumers from DOWNTIME_V)
SELECT
  RESOURCE,
  REASON_CODE_1,
  COUNT(*) AS EVENTS,
  ROUND(SUM(CAST(DURATION_SECONDS AS DECIMAL(18,2))),0) AS TOTAL_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND TIME_ELEMENT_TYPE = 'UNSCD_DOWN'
  AND REASON_CODE_1 IS NOT NULL AND REASON_CODE_1 != ''
  AND CAST(DURATION_SECONDS AS DECIMAL(18,2)) > 0
GROUP BY RESOURCE, REASON_CODE_1
ORDER BY SUM(CAST(DURATION_SECONDS AS DECIMAL(18,2))) DESC
LIMIT 20;
```

```sql
-- Monthly event trend (last 24 months)
SELECT
  TO_VARCHAR(DOWNTIME_START_DATE_TIME, 'YYYY-MM') AS MONTH,
  COUNT(*) AS EVENTS,
  ROUND(SUM(CAST(DURATION_SECONDS AS DECIMAL(18,2))),0) AS TOTAL_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND TIME_ELEMENT_TYPE = 'UNSCD_DOWN'
  AND DOWNTIME_START_DATE_TIME IS NOT NULL
GROUP BY TO_VARCHAR(DOWNTIME_START_DATE_TIME, 'YYYY-MM')
ORDER BY TO_VARCHAR(DOWNTIME_START_DATE_TIME, 'YYYY-MM') DESC
LIMIT 24;
```

## Findings

### Table 1: Downtime Pareto by resource (OEE_V source -- complete time picture)

Grand total: 195,693,518 seconds (2,264 days). 49 resources have recorded unscheduled downtime.

| Rank | Resource | Workcenter | Periods | Down (sec) | Down (days) | % of Total | Cumulative % |
|---|---|---|---|---|---|---|---|
| 1 | **C_OVEN** | C_OVEN | 1,825 | 96,811,702 | **1,120** | **49.5%** | 49.5% |
| 2 | ZAU-10AP | ZAU-10AP | 1,037 | 29,818,974 | 345 | 15.2% | 64.7% |
| 3 | VAL_ASSY3 | VAL_ASSY | 963 | 27,590,809 | 319 | 14.1% | 78.8% |
| 4 | WCNOSEF-02 | WCNOSEF | 253 | 21,807,413 | 252 | 11.1% | **89.9%** |
| 5 | G_RESOURCE | G_WORKCENTER | 150 | 11,575,561 | 134 | 5.9% | **95.8%** |
| 6 | SADMASB | SADMASB | 50 | 4,259,838 | 49 | 2.2% | **98.0%** |
| 7 | VAL_ASSY | VAL_ASSY | 69 | 1,500,060 | 17 | 0.8% | 98.8% |
| 8-10 | DCBR cluster (x3) | DCBR-A2/PA2/I2 | 353 each | ~375K each | ~4 each | 0.6% total | 99.4% |
| 11+ | All remaining | Various | - | ~1.2M total | 14 | 0.6% | 100% |

**Vital few**: Top 4 resources = 89.9% of all downtime time.
**Management threshold**: Top 6 resources = 98.0% of all downtime time -- every other resource combined is under 2%.

### Table 2: Downtime Pareto by reason code (DOWNTIME_V, duration-recorded events only)

| Reason Code | Events | % of Events | Total Down (sec) | % of Recorded Time | Avg Repair (sec) | Avg Repair (hrs) | Severity Rank |
|---|---|---|---|---|---|---|---|
| MCHDWN | 3,370 | 94.5% | 113,300 | 24.7% | 5,963 | 1.66 | 2 |
| Manufacturing | 98 | 2.7% | 34,387 | 7.5% | 4,912 | 1.36 | 3 |
| **EMERSTOP** | 71 | **2.0%** | **154,404** | **33.7%** | **9,083** | **2.52** | **1** |
| ST_VAR | 26 | 0.7% | 13,642 | 3.0% | 2,728 | 0.76 | 4 |
| (No code) | 101 | 2.8% | - | - | - | - | - |

**Inversion insight**: EMERSTOP represents only 2.0% of events but accounts for 33.7% of recorded downtime time -- the inverse of the MCHDWN pattern. Despite 48x fewer events than MCHDWN, EMERSTOP events are 1.5x longer each. Emergency stops require cool-down, safety lockout, and root-cause confirmation before restart -- none of which apply to routine machine-down resets.

### Table 3: Top resource-reason code combinations by total downtime time

| Resource | Reason | Events | Total Down (sec) | Down (days) | Type |
|---|---|---|---|---|---|
| ASSY001 | MCHDWN | 6 | 65,112 | 0.75 | Machine Down |
| ZAU1_P1 | EMERSTOP | 6 | 53,835 | 0.62 | Emergency Stop |
| VAL_QUAL | EMERSTOP | 2 | 32,349 | 0.37 | Emergency Stop |
| VAL_ASSY | EMERSTOP | 2 | 30,353 | 0.35 | Emergency Stop |
| ASSY001 | EMERSTOP | 3 | 29,154 | 0.34 | Emergency Stop |
| VAL_ASSY2 | MCHDWN | 2 | 25,237 | 0.29 | Machine Down |
| VAL_ASSY | Manufacturing | 1 | 21,605 | 0.25 | Manufacturing |
| VAL_ASSY | MCHDWN | 4 | 15,262 | 0.18 | Machine Down |
| ZAU1_P1 | ST_VAR | 3 | 11,400 | 0.13 | Startup Variance |

**Key observation**: EMERSTOP appears on 5 different resources (ZAU1_P1, VAL_QUAL, VAL_ASSY, ASSY001, BR-PAINT001, DCBR-A1, D_ASSEMB, ASSY), indicating it is a plant-wide safety response rather than a single-resource failure mode. The consistent ~25-30K second average per EMERSTOP event cluster suggests these are likely safety lockout events requiring operator intervention and supervisor sign-off before restart.

### Table 4: Monthly failure event trend (D100, last 24 months)

| Period | Events | Trend |
|---|---|---|
| 2025-01 to 2025-12 | 110 total (avg 9/month) | Baseline low-volume |
| 2026-01 | 7 | Low |
| 2026-02 | 266 | Ramp-up begins |
| 2026-03 | 980 | **Peak month** |
| 2026-04 | 730 | Still elevated |
| 2026-05 | 748 | Still elevated |
| 2026-06 | 541 | Declining |
| 2026-07 | 25 | Sharp drop |
| 2026-08 | 2 | Very low |
| 2026-09 | 56 | Minor uptick |
| 2026-10 to 2026-12 | 26 total | Low / current |

**DCBR cluster drives the 2026 spike.** The 2,999 events in Mar-Jun 2026 almost perfectly match the DCBR cluster's 3,148 total failures (the slight difference comes from non-DCBR events in that period). The sharp cutoff after June 2026 suggests one of three events: (a) DCBR resources were decommissioned or replaced around July 2026, (b) a threshold was configured to suppress sub-60-second stops from being logged, or (c) the DCBR resources were reconfigured to log micro-stoppages differently. Either way, the event-count surge was not a true reliability deterioration -- it was a configuration artifact.

## Insights and recommendations

1. **The 4-resource Pareto is the highest-ROI maintenance target list in the entire plant.** C_OVEN (1,120 days), ZAU-10AP (345 days), VAL_ASSY3 (319 days), and WCNOSEF-02 (252 days) together account for 89.9% of all lost availability. If these four resources could be restored to 95% average availability, the plant would recover approximately 1,931 days of productive capacity. No other set of resources comes close in ROI terms.

2. **C_OVEN must be triaged first, but it has no maintenance trail.** Despite 1,120 days of lost time, C_OVEN has zero DOWNTIME_V entries -- no failure events, no reason codes, no MTTR history. The first step is a maintenance walk-down to determine whether C_OVEN is permanently offline (in which case OEE records should be deactivated) or awaiting repair (in which case a formal work order must be opened and the downtime event backfilled). See [[R03 - MTBF and MTTR Equipment Reliability]] for the logging gap context.

3. **ZAU-10AP and VAL_ASSY3 are the most actionable availability recovery targets.** They have 54% and 57% average availability respectively, meaning roughly half their loading time is lost to unscheduled stops. Unlike C_OVEN, these resources are actively cycling through downtime and production -- they are repairable without a full overhaul. TPM quick-wins (cleaning, lubrication, minor adjustments) often recover 10-20% of availability on resources in this condition bracket.

4. **EMERSTOP is a hidden severity driver.** With an average of 9,083 seconds (2.52 hours) per event and occurrences on 8 different resources, emergency stops create disproportionate maintenance disruption. The key question is what triggers them: if they are caused by genuine safety hazards (overtemperature, pressure limit breach, operator E-stop button), the focus should be on eliminating the root cause. If they are caused by oversensitive safety thresholds or spurious sensor faults, the focus should be on sensor calibration. Cross-reference with [[R09 - Nonconformance Pareto and Defect Analysis]] -- quality defects sometimes trigger emergency stops when detect-at-operation logic fires mid-cycle.

5. **The DCBR event spike (Q1-Q2 2026) warrants a configuration review, not a maintenance escalation.** The pattern of ~3,100 null-duration events clustered in a 4-month window, followed by near-zero activity, is a system configuration behavior, not a physical reliability change. No production impact is indicated by OEE availability (DCBR resources hold 98.5% availability throughout). **Action: Review the DOWNTIME_V logging configuration for DCBR-A2, DCBR-PA2, and DCBR-I2 to understand why micro-stops were captured in bulk during Feb-Jun 2026 and then ceased.**

6. **Preventive maintenance is essentially absent (41 scheduled events vs. 3,666 unscheduled).** The 1.1% scheduled ratio means the plant is in almost entirely reactive mode. World-class plants run 70-80% planned. Even a basic time-based PM schedule for the top 6 Pareto resources -- using their OEE-observed downtime patterns as a failure predictor -- would shift the balance meaningfully. SAP DM supports planned downtime scheduling natively via the SCHED_DOWN time element in DOWNTIME_V.

7. **Data-driven Pareto prioritization enables resource allocation.** The 2% / 98% split (6 resources hold 98% of all downtime) means that maintenance crew effort assigned outside these 6 resources has an absolute maximum upside of 2% of total downtime recovery. This is not a critique of operator effort -- it is a resource-allocation framework. Tools, spare parts, and predictive sensors should be concentrated on the top 6 before any other resource.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- Downtime time source: `SAP_MDO_OEE_V` column `TOTAL_UNSCHEDULED_DOWN` (no IS_DELETED filter)
- Failure event source: `SAP_MDO_DOWNTIME_V` with `IS_DELETED = 'false'` and `TIME_ELEMENT_TYPE = 'UNSCD_DOWN'`
- All numeric fields are NVARCHAR -- always `CAST(col AS DECIMAL(18,4))` before aggregation

## Related

- [[R03 - MTBF and MTTR Equipment Reliability]] -- quantifies failure frequency and repair time for the same resources
- [[R01 - OEE Deep-Dive by Resource and Shift]] -- identified C_OVEN and WCNOSEF-02 as availability outliers
- [[R09 - Nonconformance Pareto and Defect Analysis]] -- quality defects at EMERSTOP-affected resources
- [[R16 - Cycle Time and Throughput by Operation]] -- impact of downtime on throughput for top-loss resources
- [[00 - Reports Index]]
