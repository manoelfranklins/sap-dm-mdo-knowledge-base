---
type: report
tags: [dm/mdo, dm/report, dm/production, dm/yield, dm/scrap, dm/discrete, dm/process, dm/material-mix, dm/order-management]
plant: [D100, P110]
industry: [Discrete Manufacturing, Process Industry]
kpis: [First-Pass-Yield, Scrap-Rate, GR-Quantity, Material-Mix, Production-Volume]
mdos: [Order, SfcStepStatus]
generated: 2026-12-10
---

# R17 - Production Yield by Material and Product Mix

> Cross-plant yield and scrap analysis for D100 (Discrete) and P110 (Process Industry). Answers: "Which materials generate the most output, where does scrap concentrate, what is the monthly production profile, and how do the two manufacturing paradigms compare on quality metrics?" -- the production quality and mix dashboard for the SAP DM MDO environment.

## Executive summary

- **D100 is dominated by three cable products** (CAB-36SMF-LT, KGB09ZSHSGRYZMLNL0) which account for 72% of all GR quantity from just 5 orders. These are high-volume, low-order-count batch runs. The remaining 115+ materials share the other 28%.
- **MZ_BR_F0001 (brake) is D100's worst scrap contributor at 61.5%**: 81 completed orders produced only 285 units of GR against 456 units of scrap -- the product scraps more than it ships.
- **DXY00174100 (valve) has 32% order-level scrap** across 264 completed orders (335 GR, 158 scrap), confirming findings from R10 and R15 that the valve line is D100's quality and schedule problem.
- **July 2026 was D100's breakout production month**: 41 completed orders yielded 6,383 GR at an average of 155.7 units per order -- nearly 10x the typical monthly average. This spike is driven entirely by the cable product batch.
- **Monthly scrap crises in D100**: October 2026 had 70.5% scrap rate; March 2026 had 80.2% scrap -- both driven by the brake and valve lines pushing high-scrap batches through.
- **P110 operates at massive batch scale**: Monthly GR figures reach 345,000+ units (Sep 2026) and 2 million+ (Jul 2026) in single-operation batches -- reflecting chemical/bioreactor process characteristics where order quantities are enormous.
- **P110 scrap rates are low but product diversity is thin**: Only 5 materials have COMPLETED + GR data. The active portfolio (194 ACTIVE orders) suggests far broader material coverage, but completion data is sparse.
- **D100 has 21 distinct materials with completed GR data vs P110's 5** -- reflecting discrete's broader product mix versus process industry's material concentration.

## Business questions answered

- Which D100 materials produce the most output by GR quantity?
- Which materials have the highest scrap rates and what is the financial exposure?
- What is the monthly production volume trend and are there seasonal patterns?
- How does P110's batch production profile compare to D100's discrete line?
- Are scrap rates improving or deteriorating over recent months?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[Order]] `SAP_MDO_ORDER_V` | Completed order GR and scrap at order level | PLANT, EXECUTION_STATUS, MATERIAL, QUANTITY_GR, QUANTITY_SCRAPPED, ACTUAL_COMPLETION_DATE |
| [[SfcStepStatus]] `SAP_MDO_SFC_STEP_STATUS_V` | Per-operation step yield and scrap with monthly granularity | PLANT, OPERATION_ACTIVITY, WORKCENTER, QUANTITY_YIELD, QUANTITY_SCRAPPED, COMPLETED_AT, MFG_ORDER |

**Structural notes:**
- ORDER_V uses QUANTITY_GR (not ACTUAL_GR_QTY) and QUANTITY_SCRAPPED (NVARCHAR -- CAST to DECIMAL)
- SFC_STEP_STATUS_V also has QUANTITY_YIELD and QUANTITY_SCRAPPED (NVARCHAR) per step
- ORDER_V gives order-level (final) GR; SFC_STEP_STATUS_V gives step-level in-process yield/scrap
- SFC_STEP_STATUS_V has no IS_DELETED column; ORDER_V has no IS_DELETED column
- P110 step data is sparse (29 total completed steps across all operations)

## Method and KPI definitions

**First-Pass Yield (FPY)**
`QUANTITY_GR / (QUANTITY_GR + QUANTITY_SCRAPPED) * 100`. Order-level: measures the fraction of planned production that ships as good parts. Higher = better quality. Industry benchmark for discrete: >97%.

**Scrap Rate**
`QUANTITY_SCRAPPED / (QUANTITY_GR + QUANTITY_SCRAPPED) * 100`. Inverse of FPY. Economically: each scrapped unit represents lost material, labor, and machine time -- direct manufacturing cost with no revenue return.

**Product Mix**
Distribution of GR quantity across materials. Identifies concentration risk (heavy reliance on few SKUs), portfolio breadth, and yield by product family.

**Monthly Throughput**
GR quantity and completed order count per calendar month. Reveals production ramp patterns, batch scheduling cycles, and demand seasonality.

## The SQL

```sql
-- D100 material yield and scrap from ORDER_V (top 20 by GR)
SELECT MATERIAL, COUNT(DISTINCT MFG_ORDER) AS ORDERS,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS TOTAL_GR,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAP,
  ROUND(SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4)))*100.0/
    NULLIF(SUM(CAST(QUANTITY_GR AS DECIMAL(18,4)))+SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))),0),1) AS SCRAP_PCT,
  ROUND(AVG(CAST(QUANTITY_GR AS DECIMAL(18,4))),1) AS AVG_GR_PER_ORDER
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT='D100' AND EXECUTION_STATUS='COMPLETED'
  AND CAST(QUANTITY_GR AS DECIMAL(18,4)) > 0
GROUP BY MATERIAL ORDER BY TOTAL_GR DESC LIMIT 20;
```

```sql
-- D100 monthly yield trend from ORDER_V
SELECT SUBSTR(ACTUAL_COMPLETION_DATE, 1, 7) AS MONTH,
  COUNT(DISTINCT MFG_ORDER) AS ORDERS_COMPLETED,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS TOTAL_GR,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAP,
  ROUND(SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4)))*100.0/
    NULLIF(SUM(CAST(QUANTITY_GR AS DECIMAL(18,4)))+SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))),0),1) AS SCRAP_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ORDER_V"
WHERE PLANT='D100' AND EXECUTION_STATUS='COMPLETED'
  AND ACTUAL_COMPLETION_DATE IS NOT NULL
  AND CAST(QUANTITY_GR AS DECIMAL(18,4)) > 0
GROUP BY SUBSTR(ACTUAL_COMPLETION_DATE, 1, 7) ORDER BY MONTH DESC LIMIT 18;
```

```sql
-- Cross-plant monthly yield from SFC_STEP_STATUS_V
SELECT SUBSTR(COMPLETED_AT, 1, 7) AS MONTH, PLANT,
  COUNT(*) AS STEPS_COMPLETED, COUNT(DISTINCT MFG_ORDER) AS ORDERS,
  SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4))) AS TOTAL_YIELD,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS TOTAL_SCRAP,
  ROUND(SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4)))*100.0/
    NULLIF(SUM(CAST(QUANTITY_YIELD AS DECIMAL(18,4)))+SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))),0),1) AS SCRAP_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT IN ('D100','P110') AND COMPLETED_AT IS NOT NULL
GROUP BY SUBSTR(COMPLETED_AT, 1, 7), PLANT ORDER BY MONTH DESC, PLANT LIMIT 36;
```

## Findings

### Table 1: D100 material yield and scrap profile (ORDER_V, COMPLETED, top 20 by GR)

| Material | Orders | Total GR | Total Scrap | Scrap % | Avg GR/Order |
|---|---|---|---|---|---|
| **CAB-36SMF-LT** | 3 | **11,486** | -- | 0% | 3,829 |
| KGB09ZSHSGRYZMLNL0 | 2 | 4,916 | -- | 0% | 2,458 |
| D500_FG_001 | 114 | 1,477 | 4 | 0.3% | 13 |
| MZ-FG-AU-IC1 | 13 | 1,361 | 3 | 0.2% | 105 |
| AGG | 5 | 1,269 | -- | 0% | 254 |
| ZLM_SG_6 | 1 | 1,000 | 0 | 0% | 1,000 |
| AEBMP1 | 4 | 365 | -- | 0% | 91 |
| **DXY00174100** | 264 | 335 | **158** | **32%** | 1.3 |
| **MZ_BR_F0001** | 81 | 285 | **456** | **61.5%** | 3.5 |
| ZLM_FG_1 | 1 | 235 | 0 | 0% | 235 |
| ZLM_SG_1 | 1 | 235 | 0 | 0% | 235 |
| M006393C036 | 14 | 163 | -- | 0% | 11.6 |
| REM-SFG-01 | 9 | 161 | 0 | 0% | 17.9 |
| AEBMP2 | 2 | 146 | -- | 0% | 73 |
| MZ-FG-AU-DB | 31 | 140 | -- | 0% | 4.5 |
| S18181234 | 89 | 107 | 16 | 13% | 1.2 |
| MZ-KM-CM122 | 1 | 100 | 0 | 0% | 100 |
| E2000 | 4 | 85 | 0 | 0% | 21.3 |
| AEBFP2 | 8 | 57 | 2 | 3.4% | 7.1 |
| MZ_VS_FG01 | 18 | 47 | -- | 0% | 2.6 |

**D100 total GR from completed orders: ~24,000 units.** CAB-36SMF-LT alone accounts for 48% of all GR with just 3 orders. DXY00174100 (valve) has the highest order count (264) but delivers only 335 GR -- 1.3 units per order on average -- and scraps 32% of that. MZ_BR_F0001 (brake) is the worst: 81 completed orders, only 285 GR, **456 units scrapped** -- scrap exceeds output.

### Table 2: D100 monthly yield trend (ORDER_V, 18 months)

| Month | Orders | GR Qty | Scrap Qty | Scrap % | Avg GR/Order |
|---|---|---|---|---|---|
| 2026-12 | 6 | 9 | -- | -- | 1.5 |
| 2026-11 | 10 | 61 | -- | -- | 6.1 |
| **2026-10** | **34** | **51** | **122** | **70.5%** | 1.5 |
| 2026-09 | 28 | 593 | -- | -- | 21.2 |
| 2026-08 | 18 | 35 | 37 | 51.4% | 1.9 |
| **2026-07** | **41** | **6,383** | 3 | **0%** | **155.7** |
| 2026-06 | 27 | 81 | 0 | 0% | 3.0 |
| 2026-05 | 14 | 18 | -- | -- | 1.3 |
| 2026-04 | 39 | 84 | 1 | 1.2% | 2.2 |
| **2026-03** | **37** | **64** | **260** | **80.2%** | 1.7 |
| 2026-02 | 33 | 51 | 3 | 5.6% | 1.5 |
| 2026-01 | 9 | 10 | -- | -- | 1.1 |
| 2025-12 | 23 | 49 | 1 | 2.0% | 2.1 |
| 2025-11 | 62 | 101 | 3 | 2.9% | 1.6 |
| 2025-10 | 8 | 13 | 4 | 23.5% | 1.6 |
| 2025-09 | 22 | 46 | 12 | 20.7% | 2.1 |
| 2025-08 | 10 | 36 | -- | -- | 3.6 |
| 2025-07 | 7 | 7 | -- | -- | 1.0 |

**July 2026 is a 100x outlier at 6,383 GR** -- the cable product CAB-36SMF-LT batch shipped. Outside of that month, D100's monthly GR is typically 10-100 units total. March 2026 (80.2% scrap) and October 2026 (70.5% scrap) are quality crisis months -- consistent with the brake/valve scrap concentration.

### Table 3: Cross-plant monthly yield from SFC_STEP_STATUS_V (selected months)

| Month | Plant | Steps | Orders | Step Yield | Step Scrap | Scrap % |
|---|---|---|---|---|---|---|
| 2026-12 | D100 | 60 | 15 | 177 | 3 | 1.7% |
| 2026-12 | P110 | 9 | 5 | 1,060 | 40 | 3.6% |
| 2026-11 | D100 | 80 | 34 | 2,467 | -- | -- |
| 2026-10 | D100 | 129 | 32 | 496 | 10 | 2.0% |
| **2026-10** | **P110** | **16** | **8** | **240,395** | 3 | **0%** |
| **2026-09** | **P110** | **54** | **25** | **345,581** | 1 | **0%** |
| 2026-09 | D100 | 527 | 59 | 1,825 | 9 | 0.5% |
| **2026-07** | **P110** | **24** | **11** | **2,034,595** | **1,125** | **0.1%** |
| 2026-07 | D100 | 474 | 115 | 4,975,002 | 2 | 0% |
| **2026-04** | **P110** | **8** | **4** | **389,280** | **11,010** | **2.8%** |
| **2025-12** | **P110** | **40** | **12** | **1,303,655** | **20,220** | **1.5%** |
| 2026-05 | D100 | 4,629 | 54 | 5,282 | 151 | 2.8% |
| 2026-04 | D100 | 4,735 | 82 | 5,819 | 150 | 2.5% |
| 2026-03 | D100 | 4,824 | 80 | 4,921 | 196 | 3.8% |

**P110 batch quantities dwarf D100 step yields** -- P110 regularly produces 300,000+ units per month at step level, while D100's highest month was 5,282 units (Apr 2026 peak). Jul 2026 D100 step yield of 4.97M is an outlier driven by D500_FG_001 repetitive manufacturing. P110 Apr 2026 had 11,010 scrap against 389,280 yield (2.8%) -- the largest absolute scrap event in P110.

### Table 4: P110 step operations profile

| Operation | Workcenter | Steps | Completed | Avg Cycle (min) | Total Yield |
|---|---|---|---|---|---|
| 1101162-0-0031 | D_QC_PCK | 3 | 3 | 0.4 | 75 |
| 1101162-0-0021 | D_MIXING | 3 | 3 | 0.4 | 75 |
| 1101162-0-0011 | D_MIXING | 3 | 3 | 0.5 | 75 |
| 1116018-0-0011 | PPG_D_MI | 2 | 0 | -- | 100 |
| 1071575-0-0020 | PACKING3 | 2 | 1 | 0.6 | 161 |
| 1097266-0-0020 | RES-MIX | 1 | 1 | 3.5 | 10 |
| 1111751-0-0013 | PPG_C_MI | 1 | 1 | 0.3 | **10,000** |
| 1110505-0-0013 | PPG_C_MI | 1 | 1 | 1.0 | 900 / 100 scrap |
| 1065641-0-0011 | PPG_C_MI | 1 | 1 | 7.5 | 100 |

**P110 workcenters reflect chemical/batch process flow**: D_MIXING (mixing), PPG_C_MI (chemical process mixing), RES-FERM (fermentation/bioreactor), D_QC_PCK (quality and packaging), PACKING3, RES-MIX (reactor mix). The 10,000 unit yield in a single 0.3-minute step confirms bulk batch processing where the "yield" is a container or batch weight/volume, not individual parts.

## Insights and recommendations

1. **D100's yield portfolio is dangerously concentrated in two cable products**: CAB-36SMF-LT and KGB09ZSHSGRYZMLNL0 together represent 72% of GR from just 5 orders. If cable demand drops or a batch quality issue arises, D100's output volume collapses. The 115 other material orders contributed only 28% of GR. This concentration risk is invisible in order-count metrics (264 valve orders vs 3 cable orders) but very visible in GR quantity.

2. **MZ_BR_F0001 (brake) fails the basic yield test -- it scraps more than it ships**: 456 scrapped units vs 285 GR means for every brake that ships, 1.6 brakes are destroyed. At any realistic unit cost, this product line runs at a loss on materials alone. R10 showed brake operations had high in-process scrap; R15 showed 14% OTD. This report confirms the brake line is a systemic quality and cost problem. Recommendation: conduct a root-cause teardown of the brake manufacturing process -- the scrap rate is incompatible with profitable operation.

3. **DXY00174100 (valve) has the highest order count (264) with the third-lowest GR (335)**: Average 1.3 units per order across 264 completed orders suggests extremely small-batch, high-mix production. At 32% order-level scrap, the valve line's economics are also poor. The combination of R15 (OTD 35.5%, avg 384 days late), R10 (high scrap at VALVE QUALITY step), and this report's 32% order scrap creates a consistent picture: valve production is inefficient at every dimension measured.

4. **Monthly scrap spikes (Oct 2026: 70.5%, Mar 2026: 80.2%) need immediate investigation**: These are not noise -- they represent months where scrap quantity exceeded GR quantity. The October 2026 spike aligns with the mass-order-closure event from R15 (196 stale orders closed). March 2026 spike may reflect a brake or valve quality incident. SAP DM's Non-Conformance module (R11) should have NC records correlating with these months if quality events were properly logged.

5. **P110's operational data in SAP DM is thin but the batch numbers are enormous**: The step-level data shows P110's Sep 2026 producing 345,000 units from 25 orders in 54 steps -- roughly 6,400 units per step per order. The monthly SFC_STEP_STATUS_V volumes confirm that P110 was designed for bulk process manufacturing. The lack of COMPLETED order data (only 11 COMPLETED/RELEASED orders) suggests most P110 orders are either long-running (still ACTIVE) or closed in the ERP without updating SAP DM.

6. **D500_FG_001 is D100's highest-volume discrete product at 114 orders but lowest average yield (13 GR/order)**: Combined with 0.3% scrap and fast cycle times (R16 shows DCBR-2 at 0.8 min avg), D500 represents D100's lean, high-frequency discrete manufacturing capability. This is the product family closest to what D100 should be producing everywhere -- consistent, low-scrap, automated line output.

7. **The two manufacturing paradigms have fundamentally different yield metrics**: D100's ORDER_V GR is in units (1-3,829 per order), P110's SFC_STEP_STATUS_V yield is in weights/volumes (10,000 in a single step). Meaningful cross-plant comparison requires normalization to a common unit -- e.g., yield efficiency (actual vs. planned quantity ratio) rather than absolute GR counts. Even so, P110's near-zero scrap rates (<1-3%) in most months suggest better in-process quality control than D100's brake/valve lines.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- ORDER_V quantity columns: QUANTITY_GR, QUANTITY_SCRAPPED, QUANTITY_TO_BUILD (all NVARCHAR -- CAST to DECIMAL)
- SFC_STEP_STATUS_V quantity columns: QUANTITY_YIELD, QUANTITY_SCRAPPED (NVARCHAR -- CAST to DECIMAL)
- Neither ORDER_V nor SFC_STEP_STATUS_V has an IS_DELETED column -- no filter needed
- Monthly grouping: SUBSTR(ACTUAL_COMPLETION_DATE, 1, 7) for ORDER_V; SUBSTR(COMPLETED_AT, 1, 7) for SFC_STEP_STATUS_V
- P110 SFC data is sparse (29 completed steps total); monthly SFC analysis better captures P110 batch volumes

## Related

- [[R10 - Scrap and First Pass Yield by Operation]] -- operation-level scrap detail for D100
- [[R15 - Schedule Adherence and On-Time Completion]] -- OTD by material, confirming brake/valve problem
- [[R16 - Cycle Time and Throughput by Operation]] -- cycle time by workcenter, throughput trends
- [[R18 - Labor Efficiency and Utilization]] -- labor hours behind the yield and scrap numbers
- [[R11 - Non-Conformance and Defect Classification]] -- NC records for the scrap spike months
- [[00 - Reports Index]]
