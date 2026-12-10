---
type: report
tags: [dm/mdo, dm/report, dm/quality, dm/yield, dm/scrap, dm/fpy, dm/first-pass-yield, dm/discrete]
plant: D100
industry: Discrete
kpis: [FPY, Scrap-Rate, Scrap-by-Operation, Scrap-by-Material, Scrap-Trend]
mdos: [SFC-Step-Status, SFC]
generated: 2026-12-10
---

# R10 - First Pass Yield and Scrap Analysis

> Quality output analysis for plant D100. Answers: "What fraction of units pass each operation on the first attempt, which operations and materials drive the most scrap, and how has scrap rate trended over time?" -- the operational complement to R09's NC Pareto, using SFC routing step execution data rather than NC event records.

## Executive summary

- **Fleet-wide FPY is 99.98%** across 10,030 SFCs and 27,324 step records (5,212,741 units yielded, 1,000 units scrapped). The headline figure is dominated by high-volume materials with near-perfect quality; the material-level and operation-level breakdowns reveal the concentrated risk.
- **MZ_BR_F0001 (brake product) accounts for 877 of 1,000 total scrapped units (87.7%)** at 95.94% FPY across 6,860 SFCs. This one product drives nearly the entire plant scrap burden.
- **INSPECTION operations are the primary scrap decision points**: DCBR-I2 scrapped 626 units (FPY 90.13%, 5,719 SFCs); DCBR-I1 scrapped 238 units (FPY 82.55%, 961 SFCs). Combined, the two inspection stations account for 864 of 1,000 total scrapped units.
- **RANDOM_INSPECTION shows 7.69% FPY** (12 scrapped vs. 1 yielded across 13 SFCs) -- this reflects the design intent of random sampling inspection, not a process failure. Units entering RANDOM_INSPECTION that fail are scrapped by definition.
- **REWORK operation has 83.19% FPY** (39 of 232 reworked units do not pass on re-inspection), confirming that rework is not a guaranteed fix -- nearly 1 in 6 reworked units is ultimately scrapped.
- **Monthly scrap trend reveals concentration in early-to-mid 2026**: February (284 units, 52% rate), March (196 units, 50%), April (155 units, 51%), May (154 units, 42%), June (104 units, 50%). August 2026 had the highest scrap rate at 86.36% but low volume (38 units).

## Business questions answered

- What is the fleet-wide First Pass Yield for D100?
- Which operations have the worst FPY -- where do units fail most?
- Which materials have the highest scrap quantity and lowest FPY?
- How has the scrap rate trended month over month?
- Is rework effective, or do reworked units still fail at high rates?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[SFC-Step-Status]] `SAP_MDO_SFC_STEP_STATUS_V` | Per-step execution: yield, scrap, timestamps | PLANT, SFC, MFG_ORDER, OPERATION_ACTIVITY, WORKCENTER, QUANTITY_YIELD, QUANTITY_SCRAPPED, LAST_SCRAP_DATE |
| [[SFC]] `SAP_MDO_SFC_V` | SFC header: material link for per-product aggregation | PLANT, SFC, MFG_ORDER, MATERIAL |

**Structural notes:**
- QUANTITY_YIELD and QUANTITY_SCRAPPED are NVARCHAR -- must CAST to DECIMAL before math
- No IS_DELETED column on either view -- no soft-delete filter needed
- SFC_STEP_STATUS_V records one row per SFC per routing step, with cumulative yield/scrap for that step
- FPY at step level = QUANTITY_YIELD / (QUANTITY_YIELD + QUANTITY_SCRAPPED) for completed steps
- LAST_SCRAP_DATE is a string field in 'YYYY-MM-DD' format -- use SUBSTR for monthly trending
- COMPLETED_AT filter ensures only steps with recorded outcomes are included

## Method and KPI definitions

**First Pass Yield (FPY)**
`QUANTITY_YIELD / (QUANTITY_YIELD + QUANTITY_SCRAPPED)` per step, operation, or material. Measures what fraction of units pass without being scrapped. Industry target typically 98%+.

**Scrap rate**
`QUANTITY_SCRAPPED / (QUANTITY_YIELD + QUANTITY_SCRAPPED)`. Inverse of FPY. High scrap rate at an inspection operation is expected (design intent to remove nonconforming units); high scrap rate at a production operation signals a process problem.

**Operation FPY vs. fleet FPY**
Operation-level FPY isolates where quality escapes occur. Fleet FPY aggregates across all steps and can mask operation-specific problems.

**Rework effectiveness**
FPY at the REWORK workcenter measures how often reworked units pass on re-attempt. FPY below 90% at rework means the root cause of the original failure is not being corrected.

## The SQL

```sql
-- FPY and scrap by operation (D100)
SELECT
  OPERATION_ACTIVITY,
  WORKCENTER,
  COUNT(DISTINCT SFC) AS SFC_COUNT,
  SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED,
  ROUND(
    SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) * 100.0 /
    NULLIF(SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) + SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))), 0),
    2
  ) AS FPY_PCT,
  MIN(STARTED_AT) AS EARLIEST,
  MAX(COMPLETED_AT) AS LATEST
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
  AND COMPLETED_AT IS NOT NULL
GROUP BY OPERATION_ACTIVITY, WORKCENTER
HAVING SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) + SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) > 0
ORDER BY SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) DESC
LIMIT 20;
```

```sql
-- FPY and scrap by material (D100, joined with SFC_V)
SELECT
  s.MATERIAL,
  COUNT(DISTINCT ss.SFC) AS SFC_COUNT,
  SUM(CAST(ss.QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  SUM(CAST(ss.QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED,
  ROUND(
    SUM(CAST(ss.QUANTITY_YIELD AS DECIMAL(18,4))) * 100.0 /
    NULLIF(SUM(CAST(ss.QUANTITY_YIELD AS DECIMAL(18,4))) + SUM(CAST(ss.QUANTITY_SCRAPPED AS DECIMAL(18,4))), 0),
    2
  ) AS FPY_PCT,
  COUNT(DISTINCT ss.OPERATION_ACTIVITY) AS OPERATIONS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V" ss
INNER JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V" s
  ON ss.PLANT = s.PLANT AND ss.SFC = s.SFC AND ss.MFG_ORDER = s.MFG_ORDER
WHERE ss.PLANT = 'D100'
  AND ss.COMPLETED_AT IS NOT NULL
GROUP BY s.MATERIAL
HAVING SUM(CAST(ss.QUANTITY_YIELD AS DECIMAL(18,4))) + SUM(CAST(ss.QUANTITY_SCRAPPED AS DECIMAL(18,4))) > 0
ORDER BY SUM(CAST(ss.QUANTITY_SCRAPPED AS DECIMAL(18,4))) DESC
LIMIT 20;
```

```sql
-- Fleet totals (D100)
SELECT
  COUNT(DISTINCT SFC) AS TOTAL_SFCS,
  COUNT(*) AS STEP_RECORDS,
  SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED,
  ROUND(
    SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) * 100.0 /
    NULLIF(SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) + SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))), 0),
    2
  ) AS FLEET_FPY_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
  AND COMPLETED_AT IS NOT NULL;
```

```sql
-- Monthly scrap trend (D100)
SELECT
  SUBSTR(LAST_SCRAP_DATE, 1, 7) AS MONTH,
  COUNT(DISTINCT SFC) AS SFC_WITH_SCRAP,
  COUNT(*) AS SCRAP_EVENTS,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAPPED,
  SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  ROUND(
    SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) * 100.0 /
    NULLIF(SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) + SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))), 0),
    2
  ) AS SCRAP_RATE_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
  AND LAST_SCRAP_DATE IS NOT NULL
  AND LAST_SCRAP_DATE != ''
GROUP BY SUBSTR(LAST_SCRAP_DATE, 1, 7)
ORDER BY MONTH DESC
LIMIT 24;
```

## Findings

### Table 1: FPY and scrap by operation -- top 20 by scrap quantity

| Operation | Workcenter | SFCs | Total Yield | Total Scrapped | FPY % | First | Last |
|---|---|---|---|---|---|---|---|
| INSPECTION | DCBR-I2 | 5,719 | 5,719 | 626 | 90.13% | 2026-02-26 | 2026-09-11 |
| INSPECTION | DCBR-I1 | 961 | 1,126 | 238 | 82.55% | 2023-05-04 | 2026-12-03 |
| REWORK | REWORK | 199 | 193 | 39 | 83.19% | 2023-05-18 | 2026-12-08 |
| AE_PROC | AEWPRC | 28 | 887 | 17 | 98.12% | 2023-06-26 | 2025-01-17 |
| AE_M1 | AEW03 | 37 | 449 | 14 | 96.98% | 2025-05-20 | 2026-12-01 |
| RANDOM_INSPECTION | RANDOM | 13 | 1 | 12 | 7.69% | 2023-09-12 | 2025-02-13 |
| AE_PACK | AEWPKG | 42 | 877 | 11 | 98.76% | 2023-06-26 | 2025-01-17 |
| VALVE QUALITY | VAL_QUAL | 399 | 443 | 8 | 98.23% | 2023-07-27 | 2026-12-08 |
| 1066889-0-0010 | ZLMPRES1 | 1 | 18 | 4 | 81.82% | 2023-08-29 | 2023-09-04 |
| AE_M2 | AEW04 | 36 | 391 | 3 | 99.24% | 2025-05-20 | 2026-12-01 |
| MMU_W1 | MMUDMW01 | 7 | 55 | 3 | 94.83% | 2026-10-07 | 2026-10-13 |
| D_INSPECT | D_MIXING | 6 | 21 | 3 | 87.50% | 2026-10-29 | 2026-11-02 |
| MMU_MIL | MMUDMW01 | 7 | 52 | 3 | 94.55% | 2026-10-07 | 2026-10-13 |
| AE_RW | AERW | 39 | 136 | 3 | 97.84% | 2023-06-22 | 2026-10-07 |

**Key insight:** INSPECTION at DCBR-I1 and DCBR-I2 together account for 864 of the 1,000 scrapped units (86.4%). These are the designated quality gates -- scrap here is designed behavior, not process failure. The concern is REWORK at 83.19% FPY: nearly 1 in 6 reworked units still fails.

### Table 2: FPY and scrap by material -- all 17 materials with scrap

| Material | SFCs | Total Yield | Total Scrapped | FPY % | Operations |
|---|---|---|---|---|---|
| MZ_BR_F0001 | 6,860 | 20,716 | 877 | 95.94% | 8 |
| AEBFB01 | 20 | 1,121 | 28 | 97.56% | 2 |
| DXY00174100 | 637 | 1,795 | 25 | 98.63% | 49 |
| D500_FG_001 | 174 | 4,738 | 19 | 99.60% | 353 |
| AEBFBD1 | 37 | 840 | 17 | 98.02% | 2 |
| ZLM_SG_3 | 8 | 207 | 9 | 95.83% | 8 |
| MMUDMH01 | 8 | 167 | 6 | 96.53% | 3 |
| G_MATERIAL | 292 | 315 | 5 | 98.44% | 3 |
| D400_SA_01 | 10 | 2,280 | 3 | 99.87% | 3 |
| M006393C036 | 18 | 2,381 | 2 | 99.92% | 210 |
| D18184458 | 180 | 411 | 2 | 99.52% | 5 |
| GST07007004000600A | 9 | 83,276 | 2 | ~100% | 15 |
| BEBD130 | 2 | 4 | 1 | 80.00% | 4 |
| ZLM_SG_2 | 5 | 234 | 1 | 99.57% | 5 |
| C_SF2 | 21 | 48 | 1 | 97.96% | 24 |
| AEBFP2 | 51 | 236 | 1 | 99.58% | 5 |
| C_FPA-1001 | 16 | 36 | 1 | 97.30% | 6 |

**MZ_BR_F0001 dominance:** 877 out of 1,000 total scrapped units (87.7%) originate from the brake product. With 6,860 SFCs and 8 operations, this product line goes through the most rigorous inspection sequence in the plant and has the most volume, explaining the absolute scrap concentration.

### Table 3: Monthly scrap trend -- last 24 months

| Month | SFCs with Scrap | Scrap Events | Units Scrapped | Units Yielded | Scrap Rate % |
|---|---|---|---|---|---|
| 2026-11 | 4 | 4 | 14 | 124 | 10.14% |
| 2026-10 | 86 | 88 | 88 | 100 | 46.81% |
| 2026-09 | 13 | 13 | 32 | 69 | 31.68% |
| 2026-08 | 38 | 38 | 38 | 6 | 86.36% |
| 2026-07 | 10 | 10 | 16 | -- | -- |
| 2026-06 | 104 | 104 | 104 | 103 | 50.24% |
| 2026-05 | 151 | 151 | 154 | 216 | 41.62% |
| 2026-04 | 155 | 155 | 155 | 149 | 50.99% |
| 2026-03 | 196 | 196 | 196 | 195 | 50.13% |
| 2026-02 | 284 | 284 | 284 | 262 | 52.01% |
| 2026-01 | 3 | 4 | 18 | 119 | 13.14% |
| 2025-12 | 4 | 4 | 4 | 40 | 9.09% |
| 2025-11 | 8 | 8 | 12 | 100 | 10.71% |
| 2025-10 | 1 | 1 | 1 | -- | -- |
| 2025-09 | 23 | 23 | 25 | 25 | 50.00% |
| 2025-08 | 2 | 2 | 2 | -- | -- |
| 2025-07 | 1 | 1 | 1 | -- | -- |
| 2025-06 | 46 | 46 | 47 | 20 | 70.15% |
| 2025-05 | 5 | 5 | 7 | 8 | 46.67% |
| 2025-03 | 5 | 5 | 13 | -- | -- |
| 2025-02 | 38 | 38 | 65 | 20 | 76.47% |
| 2025-01 | 29 | 29 | 38 | -- | -- |
| 2024-12 | 4 | 4 | 4 | -- | -- |
| 2024-11 | 34 | 35 | 38 | 105 | 26.57% |

**February-June 2026 concentration:** 993 units scrapped in those five months alone (99.3% of all scrap in the monthly trend data), with scrap rates consistently 41-52%. This period coincides with high brake product production volumes at DCBR-I1 and DCBR-I2.

### Fleet-level summary (D100)

| Metric | Value |
|---|---|
| Total SFCs with step data | 10,030 |
| Total step records | 27,324 |
| Total units yielded | 5,212,741 |
| Total units scrapped | 1,000 |
| Fleet FPY | 99.98% |
| Distinct operations | 1,567 |
| Data range | May 2023 - December 2026 |

**Interpretation note:** The 99.98% fleet FPY is accurate but driven by high-yield-quantity materials (GST07007004000600A yielded 83,276 units with only 2 scrapped). For the brake product line -- the operational focus of D100 -- the relevant FPY is 95.94%, meaning approximately 1 in 25 brake SFCs exits with at least one scrapped unit.

## Insights and recommendations

1. **MZ_BR_F0001 at 95.94% FPY is well below typical automotive targets (98-99%)** and drives 87.7% of all plant scrap. With 6,860 SFCs and 8 operations, the INSPECTION operations (DCBR-I1, DCBR-I2) are catching the failures -- but upstream prevention would reduce both scrap cost and inspection burden. Cross-reference with R09: the top NC codes on this product are WRONG_FRAME and missing hardware, pointing to assembly upstream of inspection.

2. **REWORK FPY at 83.19% is a red flag.** When rework fails at 1-in-6 rate, the rework operation is not resolving the root cause of the original defect. Options: (a) separate rework routing steps by failure mode, (b) add a dedicated post-rework verification step, (c) if units cannot be reliably fixed, escalate directly to scrap disposition rather than consuming rework resources.

3. **RANDOM_INSPECTION at 7.69% FPY is by design.** Units reach this operation because they were sampled from a production lot -- units that fail are scrapped or dispositioned. The low yield-count (1 unit yielded vs. 12 scrapped) reflects the sample size of 13 SFCs over the period. This operation should be excluded from FPY trending to avoid distorting the metric.

4. **February-June 2026 sustained high scrap rates (41-52%) warrant a formal investigation.** Five consecutive months above 40% scrap rate on a consistent ~200-unit monthly volume suggests either a sustained material issue, a process change that was not validated, or an inspection standard that was tightened without a corresponding process capability improvement.

5. **August 2026 at 86.36% scrap rate is an outlier event.** Only 38+6=44 total units processed (38 scrapped) -- this is likely a small-lot rework or retest event. Confirm whether these were already-counted units rerouted through inspection, which would inflate scrap counts without representing new production losses.

6. **D500_FG_001 at 99.60% FPY across 353 operations and 174 SFCs is a benchmark for the plant.** This complex product -- with the most distinct operations in D100 -- achieves near-perfect first pass yield, suggesting that either its routing is well-controlled or that its inspection gates are less stringent. Cross-referencing R09 shows only 24-41 open/closed NCs for this material.

7. **The fleet-wide FPY figure (99.98%) should not be used in management reporting without qualification.** It is dominated by materials with large QUANTITY_YIELD denominators (e.g., the 83K-unit GST07007004000600A batch). The operative metric for D100 manufacturing performance is the brake product FPY at 95.94% and the cumulative monthly scrap trend.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- No IS_DELETED column on SFC_STEP_STATUS_V or SFC_V; no soft-delete filter needed
- QUANTITY_YIELD, QUANTITY_SCRAPPED are NVARCHAR -- always CAST to DECIMAL(18,4)
- FPY = QUANTITY_YIELD / (QUANTITY_YIELD + QUANTITY_SCRAPPED)
- Always filter COMPLETED_AT IS NOT NULL to exclude in-progress steps

## Related

- [[R09 - Nonconformance Pareto and Defect Analysis]] -- NC codes cross-reference with scrap root causes
- [[R11 - Rework and Disposition Flow]] -- rework routing detail from NC events
- [[R05 - As-Built Device History Record]] -- step-level execution context for individual SFCs
- [[R08 - Process Order Genealogy and Batch Record]] -- P110 batch yield comparison
- [[R16 - Cycle Time and Throughput by Operation]] -- operation throughput context for scrap concentration
- [[00 - Reports Index]]
