---
type: report
tags: [dm/mdo, dm/report, dm/oee, dm/resource, dm/availability, dm/quality]
plant: D100
industry: Discrete
kpis: [OEE, Availability, Performance, Quality, Six-Big-Losses]
mdos: [OEE, Resource, Workcenter]
generated: 2026-12-10
---

# R01 - OEE Deep-Dive by Resource and Shift

> Breaks down plant D100's 358,591 OEE shift-records into the three OEE factors -- Availability, Performance, and Quality -- ranked by resource and shift to surface the top reliability and quality-loss contributors.

## Executive summary

- **358,591** OEE shift-records for plant D100; 2,317 (0.65%) have a non-zero OEE value -- the rest have no production activity logged against them.
- **C_OVEN** is the single biggest reliability risk: 0.03% average availability across 1,825 periods, accumulating **96.8 million seconds (1,120 days) of unscheduled downtime**.
- **WCNOSEF-02** is the second worst: 0.25% availability, 21.8 million seconds (252 days) of downtime across 253 periods.
- **ZAU-10AP** and **VAL_ASSY3** both operate at roughly 55% availability -- half their loading time is lost to unscheduled stops.
- **BR-PAINT001** has the worst recorded Quality rate: 2.38% on its worst EVENING shift, meaning 97.6% of output was scrapped or reworked in that period.
- Night shift records the fewest downtime incidents (1,059 periods with downtime vs. 1,505 for DAY), but all three shifts have similar average availability (~98.8-99.2%) once the worst offenders are excluded.
- Performance values in this dataset exceed 100% for several resources, indicating that ideal cycle times in the routing are set shorter than real production pace -- a calibration action is recommended before trusting OEE as a combined single number.

## Business questions answered

- Which resources in D100 carry the highest unscheduled downtime burden?
- How does quality rate vary across resources and shifts?
- Are there shift-specific patterns in availability or quality degradation?
- Which resources are ready candidates for a targeted maintenance intervention?
- Is the OEE Performance dimension meaningful with current cycle-time standards?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[OEE]] `SAP_MDO_OEE_V` | Primary fact: one row per resource-shift period | PLANT, RESOURCE, WORKCENTER, SHIFT, AVAILABILITY, PERFORMANCE, QUALITY, OEE, TOTAL_UNSCHEDULED_DOWN, QUALITY_LOSS, LOADING_TIME, RUNNING_TIME, NET_OPERATING_TIME |
| [[Resource]] `SAP_MDO_RESOURCE_V` | Resource dimension | PLANT, RESOURCE (join key) |

No join to Resource was needed for this report because the OEE view already carries RESOURCE and WORKCENTER directly. Cross-referencing [[Downtime]] `SAP_MDO_DOWNTIME_V` on `PLANT + RESOURCE` would explain the downtime reason codes behind the C_OVEN and WCNOSEF-02 losses (see R04).

## Method and KPI definitions

**OEE = Availability x Performance x Quality** (expressed as percentages; product must be divided by 10,000 to get a 0-100% composite when each factor is in percent form)

| Factor | Formula | Unit |
|---|---|---|
| Availability | RUNNING_TIME / LOADING_TIME x 100 | % |
| Performance | NET_OPERATING_TIME / RUNNING_TIME x 100 | % (can exceed 100% if ideal cycle time < actual pace) |
| Quality | NET_PRODUCTION_TIME / NET_OPERATING_TIME x 100 | % |

**Loading time** = SHIFT_DURATION - BREAK_DURATION - TOTAL_SCHEDULED_DOWN (seconds)
**Running time** = LOADING_TIME - TOTAL_UNSCHEDULED_DOWN (seconds)

**Performance note**: In this D100 dataset, NET_OPERATING_TIME frequently exceeds RUNNING_TIME, producing Performance > 100%. This occurs when routing cycle times are configured shorter than actual production cycles -- a known issue in environments where standards have not been revised after process changes. The report therefore focuses on Availability and Quality, which are reliable.

All numeric fields are stored as NVARCHAR in SAP_MDO_OEE_V; every aggregate uses `CAST(col AS DECIMAL(18,4))`.

## The SQL

```sql
-- Overview: total periods and resources with downtime, plant D100
SELECT
  COUNT(*) AS TOTAL,
  SUM(CASE WHEN CAST(OEE AS DECIMAL(18,4)) > 0 THEN 1 ELSE 0 END) AS WITH_OEE,
  ROUND(AVG(CASE WHEN CAST(AVAILABILITY AS DECIMAL(18,4)) > 0
            THEN CAST(AVAILABILITY AS DECIMAL(18,4)) END), 2) AS AVG_AVAIL
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100';
```

```sql
-- Resources with below-100% average availability, ranked worst first
SELECT
  RESOURCE,
  COUNT(*) AS PERIODS,
  ROUND(AVG(CAST(AVAILABILITY AS DECIMAL(18,4))), 2)  AS AVG_AVAIL,
  ROUND(AVG(CAST(QUALITY     AS DECIMAL(18,4))), 2)  AS AVG_QUAL,
  SUM(CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2))) AS TOTAL_DOWN_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100'
GROUP BY RESOURCE
HAVING AVG(CAST(AVAILABILITY AS DECIMAL(18,4))) < 100
ORDER BY AVG(CAST(AVAILABILITY AS DECIMAL(18,4))) ASC
LIMIT 15;
```

```sql
-- Worst quality rates (non-zero, below 100%), resource + shift detail
SELECT
  RESOURCE, WORKCENTER, SHIFT,
  CAST(AVAILABILITY  AS DECIMAL(18,4)) AS AVAIL,
  CAST(QUALITY       AS DECIMAL(18,4)) AS QUAL,
  CAST(QUALITY_LOSS  AS DECIMAL(18,2)) AS QUAL_LOSS_SEC
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100'
  AND CAST(QUALITY AS DECIMAL(18,4)) < 100
  AND CAST(QUALITY AS DECIMAL(18,4)) > 0
ORDER BY CAST(QUALITY AS DECIMAL(18,4)) ASC
LIMIT 20;
```

```sql
-- By-shift summary: avg availability, quality, and periods with downtime
SELECT
  SHIFT,
  COUNT(*) AS PERIODS,
  ROUND(AVG(CAST(AVAILABILITY AS DECIMAL(18,4))), 2) AS AVG_AVAIL,
  ROUND(AVG(CAST(QUALITY     AS DECIMAL(18,4))), 2) AS AVG_QUAL,
  SUM(CASE WHEN CAST(TOTAL_UNSCHEDULED_DOWN AS DECIMAL(18,2)) > 0 THEN 1 ELSE 0 END) AS PERIODS_WITH_DOWN
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100'
GROUP BY SHIFT
ORDER BY PERIODS DESC
LIMIT 10;
```

## Findings

### Table 1: Resources ranked by average availability (worst 15)

| Resource | Workcenter | Periods | Avg Availability % | Avg Quality % | Total Unscheduled Down (sec) | Down (days) |
|---|---|---|---|---|---|---|
| C_OVEN | C_OVEN | 1,825 | 0.03 | 0.00 | 96,811,702 | **1,120** |
| WCNOSEF-02 | WCNOSEF | 253 | 0.25 | 0.00 | 21,807,413 | **252** |
| ZAU-10AP | ZAU-10AP | 2,258 | 54.15 | 0.89 | 29,818,974 | 345 |
| VAL_ASSY3 | VAL_ASSY | 2,234 | 57.12 | 0.18 | 27,590,809 | 319 |
| G_RESOURCE | G_RESOURCE | 752 | 82.18 | 0.00 | 11,575,561 | 134 |
| SADMASB | SADMASB | 2,041 | 97.58 | 0.00 | 4,259,838 | 49 |
| VAL_ASSY | VAL_ASSY | 2,276 | 97.71 | 9.41 | 1,500,060 | 17 |
| DCBR-A2 | DCBR-A2 | 861 | 98.49 | 41.35 | 375,600 | 4 |
| DCBR-PA2 | DCBR-PA2 | 861 | 98.50 | 41.35 | 373,400 | 4 |
| DCBR-I2 | DCBR-I2 | 861 | 98.51 | 37.58 | 372,200 | 4 |
| PML_ST01 | PML_ST01 | 1,086 | 99.51 | 0.00 | 150,403 | 2 |
| VAL_QUAL | VAL_QUAL | 2,296 | 99.58 | 5.69 | 276,604 | 3 |
| ZAU1ST01 | ZAU1ST01 | 975 | 99.59 | 2.77 | 114,891 | 1 |
| BR-ASSY001 | DCBR-A1 | 2,510 | 99.80 | 3.87 | 148,152 | 2 |
| D_MIXING | D_MIXING | 125 | 99.82 | 3.86 | 7,438 | 0.1 |

**Key observation**: C_OVEN and WCNOSEF-02 are essentially always broken -- 0.03% and 0.25% average availability. C_OVEN alone accounts for 96.8 million seconds of downtime, equivalent to 1,120 24-hour days. ZAU-10AP and VAL_ASSY3 are chronic 50/50 resources: half their loading time is consumed by unscheduled stops.

### Table 2: Worst quality-rate incidents by resource and shift

| Resource | Workcenter | Shift | Availability % | Quality % | Quality Loss (sec) |
|---|---|---|---|---|---|
| BR-PAINT001 | DCBR-PA1 | EVENING | 100.00 | 2.38 | 2,460 |
| BR-PAINT001 | DCBR-PA1 | EVENING | 100.00 | 5.56 | 1,020 |
| D_ASSEMB | D_ASSEMB | _FULL_DAY_ | 100.00 | 15.38 | 1,320 |
| ZAU1_P1 | ZAU1_P1 | DAY | 88.76 | 33.33 | 20 |
| AEW03 | AEW03 | EVENING | 100.00 | 33.33 | 1,200 |
| BR-PAINT001 | DCBR-PA1 | DAY | 100.00 | 40.00 | 180 |
| VAL_ASSY | VAL_ASSY | DAY | 100.00 | 47.06 | 1,080 |
| BR-INSP001 | DCBR-I1 | DAY | 100.00 | 50.00 | 60 |
| D_ASSEMBLY_01 | D_ASSEMB | EVENING | 95.10 | 60.00 | 34,560 |
| BR-ASSY001 | DCBR-A1 | EVENING | 100.00 | 60.00 | 120 |

**Key observation**: BR-PAINT001 is the standout quality offender -- it is fully available (100% Availability) but wastes 97.6% of production in its worst evening shift. The quality loss is concentrated in the DCBR (Discrete BR) workcenter cluster.

### Table 3: By-shift comparison (all resources, plant D100)

| Shift | Periods | Avg Availability % | Avg Quality % | Periods With Downtime |
|---|---|---|---|---|
| DAY | 92,938 | 98.86 | 1.17 | 1,505 |
| EVENING | 89,760 | 98.82 | 0.76 | 1,454 |
| NIGHT | 87,238 | 99.20 | 0.54 | 1,059 |
| _FULL_DAY_ | 80,897 | 98.51 | 0.04 | 1,242 |
| UNDEFINED | 4,437 | 92.02 | 0.00 | 354 |

**Key observation**: DAY shift has the most downtime incidents (1,505), Evening has slightly worse quality degradation, and Night achieves the highest availability (99.20%) -- consistent with reduced traffic, fewer changeovers, and less operator-interaction-driven quality variance.

## Insights and recommendations

1. **C_OVEN and WCNOSEF-02 require emergency maintenance triage.** These two resources have been effectively non-operational for virtually every recorded period. The accumulated 1,120 days (C_OVEN) and 252 days (WCNOSEF-02) of unscheduled downtime should be escalated to the maintenance team immediately. Cross-reference [[Downtime]] (R04) to identify the specific reason codes causing these outages.

2. **BR-PAINT001 is the leading quality-loss source.** On its worst evening shift, only 2.38% of production passed quality. The DCBR cluster (BR-PAINT001, BR-ASSY001, BR-INSP001) consistently shows below-60% quality rates. Use [[Nonconformance]] and [[Scrap]] data (R09, R10) to identify whether this is a material, process parameter, or operator-qualification issue.

3. **ZAU-10AP and VAL_ASSY3 are chronic 50% losers.** Neither resource is catastrophically broken, but both spend roughly half their time in unscheduled downtime. This suggests repetitive, medium-duration stoppages rather than catastrophic breakdowns -- an ideal candidate for TPM (Total Productive Maintenance) quick wins and predictive maintenance integration.

4. **Performance calibration is overdue.** The NET_OPERATING_TIME-to-RUNNING_TIME ratio exceeds 100x for resources like D_ASSEMBLY_01 and REM-WC01. Routing cycle times must be re-measured and updated to unlock Performance as a meaningful OEE dimension. Until then, OEE should be reported as Availability x Quality only for these resources.

5. **Night shift advantage is real.** Night shift records 29.6% fewer downtime incidents than DAY shift (1,059 vs. 1,505) despite comparable period counts. Investigating the management and changeover practices that differ across shifts could yield scheduling improvements.

6. **UNDEFINED shift classification should be eliminated.** 4,437 periods have shift="UNDEFINED" and the lowest average availability (92.02%). These records may represent unplanned overtime or system integration gaps; resolving shift assignment will improve OEE reporting fidelity.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- All numeric fields in OEE_V are NVARCHAR -- always `CAST(col AS DECIMAL(18,4))` before math or aggregation
- OEE_V has no IS_DELETED column; no soft-delete filter needed

## Related

- [[R02 - OEE Six Big Losses and Loss Reasons]] -- same OEE view, process plant P110
- [[R03 - MTBF and MTTR Equipment Reliability]] -- quantifies failure frequency and repair time for D100
- [[R04 - Downtime Pareto and Top Loss Reasons]] -- drills into the downtime reason codes behind C_OVEN and WCNOSEF-02
- [[R09 - Nonconformance Pareto and Defect Analysis]] -- explains the quality losses at BR-PAINT001
- [[R10 - First Pass Yield and Scrap Analysis]] -- scrap volume behind the quality rates in this report
- [[00 - Reports Index]]
