---
type: report
tags: [dm/mdo, dm/report, dm/genealogy, dm/batch, dm/process-industry, dm/traceability, dm/lot-trace, dm/sfc, dm/batch-record]
plant: P110
industry: Process
kpis: [Batch-Genealogy, Lot-Coverage, Batch-Size, Assembly-Coverage, Input-Traceability]
mdos: [SFC, SFC-Assembly, SFC-Step-Status]
generated: 2026-12-10
---

# R08 - Process Order Genealogy and Batch Record

> The process industry counterpart to R05/R06. Answers: "For a given output batch from P110, what were the input raw material lots, what operations were performed, and what quantities were transformed?" -- the electronic Batch Manufacturing Record (BMR). Contrasts sharply with D100: P110 achieves 88.7% lot trace coverage on DONE batches (vs. D100's 9.9%), confirming that batch genealogy is fully operational in the process plant.

## Executive summary

- **354 DONE process orders** in P110 represent **5,003,720 total units** (liters/kg depending on material) across 10 distinct finished goods. Average batch size is 14,135 units per process order -- orders of magnitude larger than D100's 1-unit discrete SFCs.
- **P110 lot trace coverage is 88.7% for DONE batches (314 of 354)** -- dramatically better than D100's 9.9%. All 20 top components have 97-100% lot coverage. The process industry configuration enforces raw material lot capture as standard practice.
- **MZ_C_SP01 is the dominant finished good**: 156 DONE process orders with a combined 922,981 units, spanning from May 2023 to March 2026. ACTIVE orders: 83 orders, 25,327 units currently in production.
- **Largest single batch**: order on ZETHANE resource yielded 51,819,853 units in a single process step -- consistent with bulk chemical/ethylene production where "units" are liters or cubic meters.
- **Top input lot P110IR18** (RM_C_106) feeds 187 finished-good batches over 3+ years. Lots P110IR16/17/18/20 (the C-series raw materials) all exceed 185 SFC scope -- any quality event on these long-lived lots would trigger a recall spanning the full production history.

## Business questions answered

- For a given finished-good batch, which raw material lots were consumed (upward lot trace)?
- What operations and resources processed the batch, and what quantities were yielded vs. scrapped?
- How does P110's lot coverage compare to D100 -- is the process plant's batch record reliable for regulatory audits?
- Which input lots have the largest potential recall scope?
- How does P110's "batch SFC" model differ structurally from D100's serialized SFC model?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[SFC]] `SAP_MDO_SFC_V` | Process order header: material, status, quantities, timestamps | PLANT, SFC, MFG_ORDER, MATERIAL, STATUS, QUANTITY_SFC_BUILD, DONE_AT |
| [[SFC-Assembly]] `SAP_MDO_SFC_ASSEMBLY_V` | Input component/raw material genealogy with lot references | PLANT, SFC, MFG_ORDER, BOM_COMPONENT_MATERIAL, COMPONENT_INVENTORY, IS_DELETED |
| [[SFC-Step-Status]] `SAP_MDO_SFC_STEP_STATUS_V` | Process step execution: operations, resources, yield, scrap | PLANT, SFC, MFG_ORDER, OPERATION_ACTIVITY, RESOURCE, QUANTITY_YIELD, QUANTITY_SCRAPPED |

**Structural notes:**
- In P110, SFC = process order batch identifier (not a serialized unit as in D100)
- QUANTITY_SFC_BUILD in SFC_V holds the batch quantity in the production UOM (liters, kg, units)
- SFC_ASSEMBLY_V: always filter IS_DELETED = 'false'
- SFC_V and SFC_STEP_STATUS_V: no IS_DELETED column; no soft-delete filter needed
- STATUS capitalization inconsistency: 'New' and 'NEW' appear as separate rows in P110 (same issue as D100); apply UPPER(STATUS) normalization in production queries

## Method and KPI definitions

**Batch Manufacturing Record (BMR)**
Full audit trail for a process order: SFC_V (order header + quantities) + SFC_STEP_STATUS_V (operations + resources + yield/scrap per step) + SFC_ASSEMBLY_V (input materials + lot references). Together these three views satisfy the electronic batch record requirement for GMP-regulated process industries.

**Lot coverage rate (P110)**
`Assembly records with non-null COMPONENT_INVENTORY / Total assembly records`
P110 achieves 97-100% per component -- nearly every input raw material has a lot reference, enabling full upward traceability from finished-good batch to supplier lot.

**Batch size distribution**
In process manufacturing, "one SFC" is not "one unit." QUANTITY_SFC_BUILD holds the actual production quantity. Analyzing this distribution reveals operational batch sizing patterns, minimum economical batch sizes, and outliers (over- or under-production).

**Input-to-output genealogy**
`SFC_ASSEMBLY_V JOIN SFC_V` -- maps input lots to finished-good batches. The reverse query (lot to SFC) performs upward lot trace.

## The SQL

```sql
-- P110 process order overview by material and status
SELECT
  MATERIAL, STATUS,
  COUNT(DISTINCT SFC) AS SFC_COUNT,
  COUNT(DISTINCT MFG_ORDER) AS ORDER_COUNT,
  SUM(CAST(QUANTITY_SFC_BUILD AS DECIMAL(18,4))) AS TOTAL_QTY,
  MIN(CREATED_AT) AS EARLIEST,
  MAX(CREATED_AT) AS LATEST
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V"
WHERE PLANT = 'P110'
GROUP BY MATERIAL, STATUS
ORDER BY COUNT(DISTINCT SFC) DESC
LIMIT 30;
```

```sql
-- P110 component lot coverage (input genealogy quality)
SELECT
  a.BOM_COMPONENT_MATERIAL AS COMPONENT,
  COUNT(DISTINCT a.SFC) AS SFC_COUNT,
  COUNT(DISTINCT a.MFG_ORDER) AS ORDER_COUNT,
  COUNT(*) AS ASSEMBLY_RECORDS,
  SUM(CASE WHEN a.COMPONENT_INVENTORY IS NOT NULL AND a.COMPONENT_INVENTORY != '' THEN 1 ELSE 0 END) AS RECORDS_WITH_LOT,
  ROUND(SUM(CASE WHEN a.COMPONENT_INVENTORY IS NOT NULL AND a.COMPONENT_INVENTORY != '' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1) AS LOT_COVERAGE_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V" a
WHERE a.PLANT = 'P110' AND a.IS_DELETED = 'false'
GROUP BY a.BOM_COMPONENT_MATERIAL
ORDER BY COUNT(DISTINCT a.SFC) DESC
LIMIT 20;
```

```sql
-- P110 top input lots by batch impact scope
SELECT
  a.COMPONENT_INVENTORY AS LOT,
  a.BOM_COMPONENT_MATERIAL AS COMPONENT,
  COUNT(DISTINCT a.SFC) AS AFFECTED_SFCS,
  COUNT(DISTINCT a.MFG_ORDER) AS ORDERS,
  COUNT(DISTINCT s.MATERIAL) AS DISTINCT_FG,
  MIN(s.DONE_AT) AS EARLIEST_USE,
  MAX(s.DONE_AT) AS LATEST_USE
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V" a
INNER JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V" s
  ON a.PLANT = s.PLANT AND a.SFC = s.SFC AND a.MFG_ORDER = s.MFG_ORDER
WHERE a.PLANT = 'P110' AND a.IS_DELETED = 'false'
  AND a.COMPONENT_INVENTORY IS NOT NULL AND a.COMPONENT_INVENTORY != ''
GROUP BY a.COMPONENT_INVENTORY, a.BOM_COMPONENT_MATERIAL
ORDER BY COUNT(DISTINCT a.SFC) DESC
LIMIT 20;
```

```sql
-- P110 fleet-level batch record completeness
SELECT
  s.STATUS,
  COUNT(DISTINCT s.SFC) AS SFC_COUNT,
  COUNT(DISTINCT s.MFG_ORDER) AS ORDER_COUNT,
  SUM(CAST(s.QUANTITY_SFC_BUILD AS DECIMAL(18,4))) AS TOTAL_QUANTITY,
  COUNT(DISTINCT CASE WHEN a.SFC IS NOT NULL THEN s.SFC END) AS WITH_ASSEMBLY,
  COUNT(DISTINCT CASE WHEN a.SFC IS NOT NULL AND a.COMPONENT_INVENTORY IS NOT NULL
    AND a.COMPONENT_INVENTORY != '' THEN s.SFC END) AS WITH_LOT_TRACE
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V" s
LEFT JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V" a
  ON s.PLANT = a.PLANT AND s.SFC = a.SFC AND s.MFG_ORDER = a.MFG_ORDER
  AND a.IS_DELETED = 'false'
WHERE s.PLANT = 'P110'
GROUP BY s.STATUS
ORDER BY COUNT(DISTINCT s.SFC) DESC;
```

## Findings

### Table 1: P110 process order overview by material (top materials, all statuses)

| Material | Status | SFC Count | Orders | Total Quantity | Earliest | Latest |
|---|---|---|---|---|---|---|
| MZQPCOETHYLENE | New | 5,593 | 4 | 5,593 | 2024-12-09 | 2025-01-27 |
| MZ_C_SP01 | DONE | 156 | 156 | 922,981 | 2023-05-10 | 2026-03-20 |
| MZ-FG-CH-CB | NEW | 106 | 106 | 368,145 | 2026-04-22 | 2026-11-11 |
| MZ_D_SP01 | NEW | 85 | 84 | 20,853 | 2025-03-06 | 2026-12-09 |
| MZ_C_SP01 | ACTIVE | 83 | 83 | 25,327 | 2023-05-10 | 2026-02-23 |
| MZ_D_SP01 | DONE | 66 | 66 | 26,949 | 2025-03-06 | 2026-12-02 |
| MZ_D_SP01 | ACTIVE | 46 | 46 | 7,294 | 2025-03-07 | 2026-12-03 |
| MZ-FG-CH-CB | ACTIVE | 28 | 28 | 270,101 | 2026-04-22 | 2026-09-25 |
| MZ-FG-CH-CB | DONE | 25 | 25 | 493,010 | 2026-04-27 | 2026-10-13 |
| MZ_C_SP01 | COMPLETED | 20 | 20 | 4,850 | 2023-11-30 | 2024-02-21 |
| 000000000054005354 | DONE | 19 | 19 | 17,011 | 2024-03-04 | 2024-05-14 |
| MZ-FG-PI-BM | DONE | 11 | 11 | 1,066 | 2025-10-01 | 2025-10-08 |
| MZ_PFG_H002 | DONE | 11 | 11 | 48 | 2025-09-23 | 2025-11-25 |
| MZQPCOETSAG | DONE | 9 | 9 | 204,273 | 2024-12-04 | 2025-01-28 |
| MZ-FG-CH-BA | DONE | 9 | 9 | 15,010 | 2026-08-25 | 2026-09-17 |
| MZ-FG-F001 | DONE | 9 | 9 | 729 | 2024-11-12 | 2025-02-27 |

**Key pattern:** MZQPCOETHYLENE has 5,593 "New" status SFCs (4 orders) with quantity 1 each -- this appears to be a large bulk order split into 5,593 individual batch SFCs awaiting processing. MZ_C_SP01 (most likely a chemical specialty product) dominates DONE production with 156 batches totaling 922,981 units since May 2023. MZ-FG-CH-CB has the largest individual batch size: 493,010 units across 25 DONE orders (avg 19,720 per batch).

### Table 2: P110 component lot coverage (top 20 by SFC count)

| Component | SFCs | Orders | Records | Lot Records | Lot Coverage |
|---|---|---|---|---|---|
| RM_C_106 | 187 | 187 | 187 | 187 | 100% |
| RM_C_105 | 186 | 186 | 186 | 186 | 100% |
| RM_C_104 | 185 | 185 | 185 | 185 | 100% |
| RM_C_107 | 178 | 178 | 180 | 180 | 100% |
| RM_C_S01 | 167 | 167 | 167 | 167 | 100% |
| MZ-RM-CH-CC | 155 | 155 | 159 | 155 | 97.5% |
| MZ-RM-CH-CW | 143 | 143 | 147 | 143 | 97.3% |
| MZ-RM-CH-PH | 136 | 136 | 136 | 136 | 100% |
| RM_C_C01 | 125 | 125 | 125 | 125 | 100% |
| RM_D_105 | 76 | 76 | 77 | 77 | 100% |
| RM_D_106 | 74 | 74 | 74 | 74 | 100% |
| RM_D_1O4 | 72 | 72 | 72 | 72 | 100% |
| RM_D_S01 | 65 | 65 | 65 | 65 | 100% |
| RM_D_107 | 65 | 65 | 66 | 66 | 100% |
| RM_D_C01 | 38 | 38 | 38 | 38 | 100% |
| ROH_P_003 | 22 | 22 | 22 | 22 | 100% |
| ROH_P_001 | 21 | 21 | 21 | 21 | 100% |
| ROH_P_002 | 21 | 21 | 21 | 21 | 100% |
| ROH_P_004 | 21 | 21 | 23 | 23 | 100% |
| ROH_P_C04 | 19 | 19 | 19 | 19 | 100% |

**Critical contrast with D100:** Every P110 input component has 97-100% lot coverage. Zero components are at "Tier 0" (no lot trace). This is the expected configuration for a GMP-regulated or food/chemical process plant where batch records are legally mandatory. The two components below 100% (MZ-RM-CH-CC at 97.5%, MZ-RM-CH-CW at 97.3%) have 4 and 4 records respectively without lot references -- likely test or development batches.

### Table 3: Top 20 input lots by batch impact scope

| Lot | Component | Affected SFCs | Orders | Distinct FG | Earliest Use | Latest Use |
|---|---|---|---|---|---|---|
| P110IR18 | RM_C_106 | 187 | 187 | 1 | 2023-12-05 | 2026-03-20 |
| P110IR17 | RM_C_105 | 186 | 186 | 1 | 2023-12-05 | 2026-03-20 |
| P110IR16 | RM_C_104 | 185 | 185 | 1 | 2023-12-05 | 2026-03-20 |
| P110IR1051 | MZ-RM-CH-CC | 155 | 155 | 1 | 2026-04-29 | 2026-10-08 |
| P110IR1134 | MZ-RM-CH-CW | 129 | 129 | 1 | 2026-06-26 | 2026-10-08 |
| P110IR20 | RM_C_C01 | 125 | 125 | 1 | 2023-12-05 | 2026-03-20 |
| P110IR19 | RM_C_S01 | 114 | 114 | 1 | 2023-12-05 | 2026-03-20 |
| P110IR22 | RM_C_107 | 114 | 114 | 1 | 2023-12-05 | 2026-03-20 |
| P110IR1053 | MZ-RM-CH-PH | 100 | 100 | 1 | 2026-04-29 | 2026-08-19 |
| P110IR683 | RM_D_106 | 74 | 74 | 1 | 2025-03-10 | 2026-12-02 |
| P110IR684 | RM_D_1O4 | 72 | 72 | 1 | 2025-03-10 | 2026-12-02 |
| P110IR682 | RM_D_105 | 61 | 61 | 2 | 2025-03-10 | 2026-08-19 |
| P110IR741 | RM_D_C01 | 38 | 38 | 1 | 2025-03-17 | 2026-12-02 |
| P110IR1253 | MZ-RM-CH-PH | 36 | 36 | 1 | 2026-08-24 | 2026-10-08 |
| P110IR1120 | RM_D_105 | 16 | 16 | 1 | 2026-07-07 | 2026-12-02 |
| P110IR280 | 000000000015234808 | 15 | 15 | 1 | 2024-03-07 | 2024-05-14 |
| P110IR1050 | MZ-RM-CH-CW | 14 | 14 | 1 | 2026-04-29 | 2026-07-17 |
| P110IR282 | 000000000015316096 | 14 | 14 | 1 | 2024-03-07 | 2024-05-14 |
| P110IR281 | 000000000015126100 | 14 | 14 | 1 | 2024-03-07 | 2024-05-14 |
| P110IR284 | 000000000015459755 | 14 | 14 | 1 | 2024-03-07 | 2024-05-14 |

**Key finding:** The RM_C_* series lots (P110IR16, 17, 18, 19, 20, 22) are single lots consumed over 27 months each (Dec 2023 to Mar 2026), feeding 114-187 DONE batches. This is characteristic of bulk raw material procurement: one large delivery creates one long-lived lot consumed batch by batch. If any of these C-series lots were implicated in a quality event, the entire 27-month production history of MZ_C_SP01 would need investigation. P110IR682 (RM_D_105) is notable as the only lot spanning 2 distinct finished goods -- a cross-product exposure.

### Table 4: Fleet-level batch record completeness by status

| Status | SFCs | Orders | Total Qty | With Assembly | With Lot Trace | Assembly % | Lot % |
|---|---|---|---|---|---|---|---|
| New | 5,603 | 14 | 59,193 | 1 | 0 | 0.0% | 0.0% |
| DONE | 354 | 352 | 5,003,720 | 317 | 314 | 89.5% | 88.7% |
| NEW | 240 | 235 | 1,100,000 | 114 | 113 | 47.5% | 47.1% |
| ACTIVE | 200 | 200 | 1,057,416 | 133 | 129 | 66.5% | 64.5% |
| IN_QUEUE | 26 | 26 | 116,104 | 18 | 17 | 69.2% | 65.4% |
| COMPLETED | 20 | 20 | 27,400 | 20 | 20 | 100% | 100% |
| DELETED | 8 | 8 | 32,016 | 1 | 1 | 12.5% | 12.5% |
| INQUEUE | 1 | 1 | 50 | 0 | 0 | 0% | 0% |

**Key observations:**
- DONE batches: 88.7% lot coverage -- the best in the plant, confirming that the genealogy configuration is enforced most reliably for completed production.
- COMPLETED: 100% assembly and lot coverage (20 of 20) -- these WIP batches have full genealogy captured before final sign-off.
- NEW (combined 'New' + 'NEW' = 5,843 SFCs): Assembly coverage is very low (0-47.5%) because genealogy is typically captured only after a batch enters active processing. The 5,593 'New' MZQPCOETHYLENE SFCs are pre-production queue entries with no processing history yet.
- STATUS capitalization issue: 'New' vs. 'NEW' and 'INQUEUE' vs. 'IN_QUEUE' appear as separate rows -- same data quality issue as D100. Combined DONE = 354; combined NEW/New = 5,843.

### Process step execution (P110 resources)

From SFC_STEP_STATUS_V, the following resources are active in P110 DONE batches:
| Resource | Type | Example Operation | Sample Batch Size |
|---|---|---|---|
| D_MIXING | Mixing reactor | 1101162-0-0021/0011/0031 | 75 units (3 batches) |
| PPG_C_MI | Chemical mixer C | Various | 100-1,000 units |
| PPG_D_MI | Chemical mixer D | Various | 0.9-200 units |
| ZETHANE | Ethylene unit | 1109794-0-0020 | 51,819,853 units |
| ZCH1BOT | Chemical bottling | 1123924-0-0020 | 20,000 units |
| PHG_T_MI | Tank mixer | 1097049-0-0030 | 1 unit |
| ZPROD | Production unit | 1108206-0-0080 | 1 unit |
| RES-PROD | Reactor production | 1097045-0-0090 | 5 units |

The ZETHANE resource producing 51,819,853 units confirms P110 includes bulk chemical production (liters or cubic meters of ethylene). The D_MIXING operations (3 records, 75 units each, steps 0011/0021/0031 within order 1101162) represent a 3-step mixing sequence: mix, mix-blue variant, then QC pack.

## Insights and recommendations

1. **P110's batch genealogy is production-ready -- the contrast with D100 is stark and informative.** At 88.7% lot trace coverage for DONE batches, P110 represents what a fully configured SAP DM installation looks like in a process context. D100's 9.9% coverage is not a system limitation -- it is a configuration gap. The P110 implementation serves as a template: every component in the BOM has COMPONENT_INVENTORY capture enabled at the assembly step.

2. **The RM_C_* lot series (P110IR16-22) represents a 27-month single-lot exposure risk.** Lots P110IR16, 17, 18, 19, 20, 22 each span December 2023 through March 2026, feeding 114-187 finished-good batches. This is standard bulk chemical procurement (one delivery = one lot), but the implication is that any quality defect discovered in RM_C_104/105/106/107/C01/S01 would implicate the entire 27-month MZ_C_SP01 production history. Recommend reviewing lot expiry policies: if the GMP requirement is to close a lot after 12 months (or at each goods receipt), these long-lived lots should be split.

3. **The MZQPCOETHYLENE "New" anomaly (5,593 SFCs, 4 orders) deserves investigation.** Over 85% of P110's total SFC count is in "New" status for one material. This could represent: (a) a large bulk polyethylene order split into 5,593 individual batch SFCs at order creation, all waiting for the first processing step; or (b) a SAP DM configuration artifact where orders are batch-exploded at release. Either way, 5,593 pre-production SFCs with no genealogy creates noise in traceability KPI dashboards. Recommend applying a STATUS filter or a date-last-updated filter to exclude pre-production queue entries from recall readiness metrics.

4. **COMPLETED batches (20 of 20, 100% lot coverage) confirm the genealogy mechanism works.** These 20 batches have perfect assembly and lot trace -- evidence that when the system is used as designed (batch reaches COMPLETED before DONE), genealogy is fully captured. The gap between ACTIVE (66.5% assembly) and COMPLETED (100%) suggests that some assembly records are captured at the COMPLETED step transition, not incrementally during processing.

5. **P110IR682 (RM_D_105) is the only cross-product lot** -- it feeds 2 distinct finished goods (61 SFCs). This is a low-risk exposure compared to D100 (where D902080371 crossed product families), but it still requires that any recall investigation for RM_D_105 quality events must check both product lines simultaneously.

6. **Process step data (SFC_STEP_STATUS_V) is sparse for P110.** Only 20 step records found for DONE batches, with a maximum of 3 records per order (order 1101162 had 3 mixing steps). This suggests that P110 either uses simplified routing (1-2 steps per order) or that step status recording is not fully utilized for all process orders. For electronic batch records to meet GMP requirements, step-level data with operator, start/end timestamps, and yield/scrap at each step is typically required. Recommend auditing which process orders are recording step-level data and which are not.

7. **D100 vs. P110 benchmark: the gap is entirely in the discrete plant's configuration.** P110 lot coverage: 88.7% (DONE). D100 lot coverage: 9.9% (DONE). The SAP DM platform supports full traceability in both plants -- the question is configuration discipline. D100's 60.1% of components at Tier 0 (zero lot coverage) can be fixed by enabling COMPONENT_INVENTORY capture at assembly, following P110's pattern.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'P110'` (SFC_V and SFC_ASSEMBLY_V)
- SFC_ASSEMBLY_V: always add `AND IS_DELETED = 'false'`
- SFC_V: no IS_DELETED column; no soft-delete filter needed
- STATUS normalization: apply `UPPER(STATUS)` to avoid 'New' vs 'NEW' split
- For process industry batch record: join SFC_V + SFC_STEP_STATUS_V + SFC_ASSEMBLY_V on PLANT, SFC, MFG_ORDER

## Related

- [[R05 - As-Built Device History Record]] -- D100 discrete DHR; R08 is the P110 process equivalent
- [[R06 - Component Genealogy and Where-Used Trace]] -- D100 component genealogy and lot trace methodology
- [[R07 - Serial Batch Traceability and Recall Readiness]] -- D100 fleet-wide recall readiness scoring (88.7% P110 lot coverage vs. 9.9% D100)
- [[R12 - SPC Data Collection Conformance]] -- P110 quality data collection and statistical process control
- [[R13 - Buyoff and Electronic Signature Compliance]] -- electronic signature layer needed for GMP-compliant batch records
- [[00 - Reports Index]]
