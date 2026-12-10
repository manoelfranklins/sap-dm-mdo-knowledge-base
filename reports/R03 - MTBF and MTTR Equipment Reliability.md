---
type: report
tags: [dm/mdo, dm/report, dm/mtbf, dm/mttr, dm/reliability, dm/downtime, dm/maintenance]
plant: D100
industry: Discrete
kpis: [MTBF, MTTR, Reliability, Availability, Downtime-Frequency]
mdos: [Downtime, OEE, Resource]
generated: 2026-12-10
---

# R03 - MTBF and MTTR Equipment Reliability

> Computes Mean Time Between Failures (MTBF) and Mean Time To Repair (MTTR) for all D100 resources by cross-referencing DOWNTIME_V failure event counts with OEE_V operating time, and ranks every resource from most reliable to most problematic.

## Executive summary

- **3,666 unscheduled downtime events** recorded across 52 resources in plant D100 (after removing 233 soft-deleted records), representing the full available failure history.
- The **DCBR cluster** (DCBR-A2, DCBR-PA2, DCBR-I2) accounts for **86% of all failure events** (3,148 of 3,666) with an MTBF of only **6.5 hours per resource** -- these machines fail nearly every shift. Repair duration is not recorded for any of their 3,148 events.
- **C_OVEN** -- the worst-performing resource in D100 with 1,120 days of downtime in OEE_V -- has **zero entries in DOWNTIME_V**. Its chronic downtime is tracked at the OEE level but never formally logged as a downtime event, making MTBF/MTTR computation impossible and creating a maintenance-process gap.
- Best measured MTBF among resources with complete data: **ASSY** at 60.3 days and **ASSY001** at 59.6 days.
- Highest measured MTTR: **VAL_ASSY2** at 11,274s (3.13 hours per repair); **VAL_ASSY3** at 10,797s (3.0 hours) -- both VAL line resources require extended repair interventions.
- **MCHDWN** (Machine Down) is the dominant failure reason code, covering 91.9% of reason-coded events (3,370 of 3,665 coded events).
- **EMERSTOP** (Emergency Stop) causes the longest average repairs at 9,082s (2.52 hours) despite only 71 events -- emergency stops are approximately 1.5x more severe to recover from than standard machine downs.

## Business questions answered

- Which D100 resources have the worst reliability (lowest MTBF)?
- How long does it typically take to restore each resource after a failure (MTTR)?
- Are MTBF and MTTR data fully captured in the system, or are there logging gaps?
- Which failure reason codes drive the most downtime time vs. most downtime events?
- Which resources are strong candidates for predictive maintenance or reliability improvement programs?
- How does the DCBR cluster's high failure frequency affect planning and scheduling?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[Downtime]] `SAP_MDO_DOWNTIME_V` | Primary fact: one row per downtime event | PLANT, RESOURCE, TIME_ELEMENT_TYPE, DURATION_SECONDS, REASON_CODE_1, IS_DELETED |
| [[OEE]] `SAP_MDO_OEE_V` | Operating time denominator for MTBF | PLANT, RESOURCE, RUNNING_TIME, AVAILABILITY |

Join: `DOWNTIME_V.RESOURCE = OEE_V.RESOURCE` (within same PLANT). No natural timestamp join needed for the aggregate -- failure count comes from DOWNTIME_V, operating time from OEE_V.

**Key structural notes:**
- DOWNTIME_V uses `TIME_ELEMENT_TYPE`: `'UNSCD_DOWN'` (unscheduled/failure) and `'SCHED_DOWN'` (planned maintenance). Only `UNSCD_DOWN` events count as failures for MTBF.
- DOWNTIME_V has IS_DELETED column; always filter `IS_DELETED = 'false'`.
- OEE_V has NO IS_DELETED column; no soft-delete filter needed.
- DURATION_SECONDS in DOWNTIME_V is NVARCHAR; use `CAST(DURATION_SECONDS AS DECIMAL(18,2))`.
- RUNNING_TIME in OEE_V is NVARCHAR; use `CAST(RUNNING_TIME AS DECIMAL(18,2))`.

## Method and KPI definitions

**MTBF (Mean Time Between Failures)**
```
MTBF = Total Operating Time / Number of Failures
     = SUM(OEE_V.RUNNING_TIME) / COUNT(DOWNTIME_V rows WHERE TIME_ELEMENT_TYPE='UNSCD_DOWN')
Unit: seconds (converted to days for readability; divide by 86,400)
```

This is a conservative plant-lifetime MTBF estimate. It uses total recorded running time from OEE_V (the full history) divided by total failure events. It is not an instantaneous rate but a fleet-wide mean over the entire dataset.

**MTTR (Mean Time To Repair)**
```
MTTR = Total Repair Time / Number of Failures with recorded duration
     = SUM(DURATION_SECONDS WHERE NOT NULL) / COUNT(events WHERE DURATION_SECONDS IS NOT NULL)
Unit: seconds (converted to hours for readability; divide by 3,600)
```

MTTR is computed only for events where DURATION_SECONDS is recorded. The DCBR cluster, G_RESOURCE, ZAU1ST03, BR-INSP001, and several others have NULL DURATION_SECONDS for all their events. The share of events with null duration is a data-quality metric in itself.

**Reliability score (qualitative)**
- World class: MTBF > 90 days, MTTR < 2 hours
- Good: MTBF 30-90 days, MTTR 2-4 hours
- Needs improvement: MTBF < 30 days OR MTTR > 4 hours
- Critical: MTBF < 1 day OR no repair events recorded

## The SQL

```sql
-- Failure count and repair time per resource (D100, unscheduled only)
SELECT
  RESOURCE,
  TIME_ELEMENT_TYPE,
  COUNT(*) AS FAILURE_COUNT,
  ROUND(SUM(CAST(DURATION_SECONDS AS DECIMAL(18,2))),0) AS TOTAL_REPAIR_SEC,
  ROUND(AVG(CAST(DURATION_SECONDS AS DECIMAL(18,2))),1) AS MTTR_SEC,
  ROUND(MIN(CAST(DURATION_SECONDS AS DECIMAL(18,2))),0) AS MIN_REPAIR_SEC,
  ROUND(MAX(CAST(DURATION_SECONDS AS DECIMAL(18,2))),0) AS MAX_REPAIR_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND TIME_ELEMENT_TYPE = 'UNSCD_DOWN'
GROUP BY RESOURCE, TIME_ELEMENT_TYPE
ORDER BY COUNT(*) DESC
LIMIT 20;
```

```sql
-- Operating time (running time) per resource from OEE_V for MTBF denominator
SELECT
  RESOURCE,
  COUNT(*) AS OEE_PERIODS,
  ROUND(SUM(CAST(RUNNING_TIME AS DECIMAL(18,2))),0) AS TOTAL_RUNNING_SEC,
  ROUND(AVG(CAST(AVAILABILITY AS DECIMAL(18,4))),2) AS AVG_AVAIL
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100'
  AND RESOURCE IN ('VAL_ASSY','BR-ASSY001','BR-PAINT001','DCBR-A2','DCBR-PA2','DCBR-I2',
                   'ZAU1_P1','D_ASSEMB','VAL_QUAL','VAL_ASSY2','VAL_ASSY3','ASSY001',
                   'ASSY','ZAU1ST03','G_RESOURCE','BR-INSP001','C_OVEN','WCNOSEF-02')
GROUP BY RESOURCE
ORDER BY RESOURCE;
```

```sql
-- Downtime summary: total events, split by type, total repair time
SELECT
  COUNT(*) AS TOTAL_EVENTS,
  COUNT(DISTINCT RESOURCE) AS RESOURCES,
  SUM(CASE WHEN TIME_ELEMENT_TYPE = 'UNSCD_DOWN' THEN 1 ELSE 0 END) AS UNSCHED_EVENTS,
  SUM(CASE WHEN TIME_ELEMENT_TYPE = 'SCHED_DOWN'  THEN 1 ELSE 0 END) AS SCHED_EVENTS,
  ROUND(SUM(CASE WHEN TIME_ELEMENT_TYPE = 'UNSCD_DOWN'
            THEN CAST(DURATION_SECONDS AS DECIMAL(18,2)) ELSE 0 END),0) AS TOTAL_REPAIR_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100' AND IS_DELETED = 'false';
```

```sql
-- Failure reason code distribution (D100, unscheduled events with reason code set)
SELECT
  REASON_CODE_1,
  COUNT(*) AS EVENTS,
  ROUND(SUM(CAST(DURATION_SECONDS AS DECIMAL(18,2))),0) AS TOTAL_SEC,
  ROUND(AVG(CAST(DURATION_SECONDS AS DECIMAL(18,2))),1) AS AVG_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND TIME_ELEMENT_TYPE = 'UNSCD_DOWN'
  AND REASON_CODE_1 IS NOT NULL
  AND REASON_CODE_1 != ''
GROUP BY REASON_CODE_1
ORDER BY COUNT(*) DESC
LIMIT 20;
```

## Findings

### Table 1: D100 downtime snapshot (all resources)

| Metric | Value |
|---|---|
| Total events (after soft-delete) | 3,713 |
| Unscheduled failure events | 3,666 |
| Scheduled maintenance events | 41 (1.1% of total) |
| Soft-deleted records excluded | 233 |
| Resources with downtime records | 52 |
| Total recorded repair time (UNSCD) | 458,125 seconds (5.3 days) |
| Events with NULL DURATION_SECONDS | approx. 3,197 (87.2% null for DCBR cluster alone) |
| Failure events with reason code | 3,565 (97.3% of UNSCD events) |

**Key observation:** The majority of D100 downtime events are unscheduled failures (99%). Only 41 scheduled maintenance entries exist, suggesting that preventive maintenance is either not planned in SAP DM or logged outside the system.

### Table 2: MTBF and MTTR by resource (computed from OEE_V + DOWNTIME_V)

MTBF = TOTAL_RUNNING_SEC (OEE_V) / FAILURE_COUNT (DOWNTIME_V). MTTR = AVG DURATION_SECONDS (DOWNTIME_V, non-null only).

| Resource | Failures | Running (sec) | MTBF (sec) | MTBF (days) | MTTR (sec) | MTTR (hrs) | Total Down (sec) | Rating |
|---|---|---|---|---|---|---|---|---|
| DCBR-A2 | 1,054 | 24,539,999 | 23,284 | **0.27 (6.5h)** | null | - | null | CRITICAL |
| DCBR-PA2 | 1,049 | 24,542,199 | 23,396 | **0.27 (6.5h)** | null | - | null | CRITICAL |
| DCBR-I2 | 1,045 | 24,543,399 | 23,489 | **0.27 (6.5h)** | null | - | null | CRITICAL |
| ZAU1ST03 | 28 | 28,549,059 | 1,019,609 | 11.8 | null | - | null | Needs Improv. |
| VAL_ASSY | 53 | 64,045,507 | 1,208,406 | 14.0 | 9,318 | 2.59 | 121,131 | Needs Improv. |
| G_RESOURCE | 43 | 53,390,696 | 1,241,644 | 14.4 | null | - | null | Needs Improv. |
| BR-ASSY001 | 48 | 72,118,248 | 1,502,464 | 17.4 | 660 | 0.18 | 660 | Needs Improv. |
| VAL_ASSY3 | 20 | 36,751,991 | 1,837,600 | 21.3 | 10,797 | 3.0 | 43,189 | Needs Improv. |
| BR-PAINT001 | 37 | 95,735,069 | 2,587,434 | 29.9 | 3,600 | 1.0 | 3,600 | Good |
| ZAU1_P1 | 26 | 65,250,088 | 2,509,619 | 29.1 | 6,578 | 1.83 | 65,775 | Needs Improv. |
| D_ASSEMB | 23 | 71,953,091 | 3,128,396 | 36.2 | 692 | 0.19 | 1,383 | Good |
| VAL_QUAL | 21 | 65,851,595 | 3,135,790 | 36.3 | 4,375 | 1.22 | 48,127 | Good |
| BR-INSP001 | 36 | 113,853,009 | 3,162,584 | 36.6 | null | - | null | Good |
| VAL_ASSY2 | 21 | 75,931,009 | 3,615,762 | 41.8 | 11,274 | **3.13** | 67,644 | Good/Watch |
| ASSY001 | 16 | 82,457,954 | 5,153,622 | **59.6** | 7,967 | 2.21 | 95,608 | Good |
| ASSY | 15 | 78,170,040 | 5,211,336 | **60.3** | 668 | 0.19 | 6,678 | Good |

**C_OVEN** (not shown above): 0 events in DOWNTIME_V despite 1,120 days of unscheduled downtime in OEE_V. Running time = 16,729s (0.19 days). MTBF and MTTR cannot be computed -- downtime not formally logged.

**WCNOSEF-02**: 1 event in DOWNTIME_V (no duration). Running time = 55,134s (0.64 days). With 252 days of OEE-measured downtime and only 1 logged failure event, the same logging gap applies as C_OVEN.

### Table 3: Failure reason code analysis (D100, unscheduled events)

| Reason Code | Events | % of Coded | Total Down (sec) | Avg Repair (sec) | Avg Repair (hrs) |
|---|---|---|---|---|---|
| MCHDWN (Machine Down) | 3,370 | 94.5% | 113,300 | 5,963 | 1.66 |
| Manufacturing | 98 | 2.7% | 34,387 | 4,912 | 1.36 |
| EMERSTOP (Emergency Stop) | 71 | 2.0% | 154,404 | 9,083 | **2.52** |
| ST_VAR (Startup Variance) | 26 | 0.7% | 13,642 | 2,728 | 0.76 |
| (No reason code) | 101 | - | - | - | - |
| **Total coded** | **3,565** | **100%** | **315,733** | - | - |

**Key observation:** EMERSTOP events (71 total) are individually the most severe -- average 9,083 seconds (2.52 hours) to resolve versus 5,963s (1.66h) for MCHDWN. Emergency stops may involve safety lockouts, cooling-down periods, or longer root-cause investigations before restart.

### DCBR cluster deep-dive

The three DCBR resources (DCBR-A2, DCBR-PA2, DCBR-I2) together account for:
- 3,148 of 3,666 failure events = **85.9% of all D100 unscheduled failures**
- MTBF of 23,284 to 23,489 seconds = approximately **6.47 to 6.52 hours**
- Average availability from OEE_V: 98.49% to 98.51%

The paradox here is striking: these machines fail every 6.5 hours yet maintain ~98.5% availability. This occurs because the recorded DURATION_SECONDS is NULL for all 3,148 events -- the system registers that a stop occurred but records no repair duration. If even a 60-second average repair duration were assumed, the 3,148 events would add up to only 52 hours of downtime across the full dataset, consistent with 98.5% availability over ~283 days of running time each.

The DCBR cluster likely experiences very frequent micro-stoppages (operator jogs, brief sensor faults, poka-yoke holds) that are logged as downtime events but resolved within seconds. These align with **Loss 3 (Minor Stoppages)** in the Six Big Losses framework -- they inflate failure counts dramatically while having minimal impact on actual availability.

## Insights and recommendations

1. **C_OVEN and WCNOSEF-02 have a maintenance-logging process gap.** Both are essentially non-functional (0.03% and 0.25% availability), yet C_OVEN has zero DOWNTIME_V entries and WCNOSEF-02 has only one. All their downtime is absorbed into OEE_V's TOTAL_UNSCHEDULED_DOWN column without being formally reported as a failure event. This means no MTBF, no MTTR, no reason code, and no repair history. The maintenance team cannot perform reliability analysis or prove ROI for repairs. **Action: Require maintenance technicians to log every downtime event in SAP DM for these resources.**

2. **The DCBR cluster's 3,148 null-duration events distort the fleet-wide failure count.** Excluding these three resources, D100 has 518 failure events. Including them, the count is 3,666 -- a 7x inflation. The DCBR failures are almost certainly micro-stoppages. **Action: Classify DCBR stops as Loss 3 (Minor Stoppages) in the OEE reason-code configuration, and set a minimum duration threshold (e.g. 60 seconds) below which downtime events are treated as cycle-time variance rather than equipment failures.**

3. **VAL_ASSY2 and VAL_ASSY3 are the highest-MTTR resources on the floor.** At 3.13 and 3.0 hours average repair time respectively, their failures require sustained technician attention. Combined with MTBF of 42 and 21 days respectively, VAL_ASSY2 is a good candidate for predictive maintenance (longer interval, longer repair), while VAL_ASSY3 (21-day MTBF, 3-hour MTTR) needs both predictive monitoring and a faster spare-parts strategy.

4. **EMERSTOP reason code requires root-cause investigation.** Only 71 events, but they average 2.52 hours each -- the most time-consuming category. Cross-reference these events with specific resources and time periods in the DOWNTIME_V details to identify whether emergency stops cluster around specific resources, shifts, or periods. If the 71 EMERSTOP events are concentrated on VAL_ASSY or ASSY001 (which have the highest measured total repair times), eliminating the EMERSTOP trigger could directly reduce MTTR for those resources.

5. **ASSY and ASSY001 are the benchmark resources.** MTBF of 60+ days with MTTR under 2.5 hours represents the best-in-class standard for this plant. Their maintenance practices, operator training materials, and spare-part stocking levels should be documented and used as the template for improving other resources. See [[R19 - Worker Certification Compliance and Expiry]] to check whether technician certifications for these resources are current.

6. **Only 1.1% of events are scheduled maintenance (41 of 3,713).** World-class plants typically aim for a 70-80% planned vs. 20-30% unplanned maintenance ratio. D100's current ratio is essentially the inverse -- almost all maintenance is reactive. A preventive maintenance program, even a simple calendar-based one for the highest-MTBF resources, would shift this balance over time. **Action: Configure scheduled maintenance plans in SAP DM for VAL_ASSY2, VAL_ASSY3, and VAL_ASSY based on their observed MTBF, then track whether MTTR decreases as technicians are prepared rather than reactive.**

7. **NULL DURATION_SECONDS limits fleet-wide repair time analysis.** Of the 3,666 unscheduled events, only the events with non-null duration contribute to MTTR. The sum of all recorded repair time is 458,125 seconds (5.3 days) -- almost certainly an undercount. Full MTTR analysis requires either (a) system configuration to mandate duration entry at close of downtime, or (b) extraction from the technician work-order system if that is separate from SAP DM.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- Downtime view: `SAP_MDO_DOWNTIME_V` with `IS_DELETED = 'false'` and `TIME_ELEMENT_TYPE = 'UNSCD_DOWN'`
- OEE view: `SAP_MDO_OEE_V` -- no IS_DELETED column; no soft-delete filter needed
- All numeric fields are NVARCHAR -- always `CAST(col AS DECIMAL(18,4))` before aggregation
- MTBF is computed as a cross-join: aggregate RUNNING_TIME per resource from OEE_V, aggregate failure count per resource from DOWNTIME_V, then join on RESOURCE

## Related

- [[R01 - OEE Deep-Dive by Resource and Shift]] -- identified C_OVEN and WCNOSEF-02 as availability outliers; this report confirms their maintenance-logging gap
- [[R04 - Downtime Pareto and Top Loss Reasons]] -- drills deeper into MCHDWN and EMERSTOP events with workcenter and time analysis
- [[R02 - OEE Six Big Losses and Loss Reasons]] -- P110 equivalent; compares RES1_BT/MDP10A failure profiles with D100 DCBR cluster
- [[R18 - Labor Efficiency and Utilization]] -- TIME_LOG data for technician hours during downtime periods
- [[R19 - Worker Certification Compliance and Expiry]] -- technician certifications relevant to MTTR improvement
- [[00 - Reports Index]]
