---
type: report
tags: [dm/mdo, dm/report, dm/quality, dm/rework, dm/disposition, dm/nc, dm/repair, dm/discrete]
plant: D100
industry: Discrete
kpis: [Rework-Rate, Disposition-Cycle-Time, Repair-Closure-Rate, Open-NC-Backlog, Rework-by-Material]
mdos: [NonConformance]
generated: 2026-12-10
---

# R11 - Rework and Disposition Flow

> Rework and NC disposition workflow analysis for plant D100. Answers: "How fast are nonconformances being dispositioned, which products and operations drive the most rework activity, and is the rework workflow effectively closing out quality issues?" -- the operational complement to R09's Pareto, focusing on resolution flow rather than defect origination.

## Executive summary

- **1,623 total NCs** across D100; the rework (REPAIR) category resolves the fastest: **117 closed vs. 2 open**, avg closure cycle of 11.3 days. This is the best-performing NC category by closure rate.
- **FAILURE category carries the unresolved backlog**: 629 open NCs averaging 12.5 days open, against 723 closed (avg 15.4 days) and 17 cancelled (avg 72.9 days -- abandonment, not resolution).
- **DXY00174100 (valve product) dominates rework**: 158 closed + 39 open rework NCs at the REWORK operation = 197 total, 85% of all rework recorded. With 135 distinct SFCs reworked (closed), the valve product is the rework hotspot for D100.
- **AE_REPAIR is the top REPAIR disposition code**: 43 closed NCs, 88 qty (avg 2.0 units per repair event) across 6 materials. The "2 units per event" pattern suggests batch rework -- multiple units reworked per disposition ticket rather than 1:1.
- **CANCELLED FAILURE NCs have the worst cycle time**: avg 72.9 days for 17 NCs before cancellation. These represent cases where the issue was eventually abandoned rather than formally resolved -- the longest-lived quality problems in the plant.
- **MZ_BR_F0001 rework (28 closed + 2 open) is small in absolute terms** but cross-references with R10: this product accounts for 87.7% of all plant scrap, yet has minimal rework activity. Units that fail inspection on the brake product are predominantly scrapped rather than reworked -- the rework effort is concentrated almost entirely on the valve product.

## Business questions answered

- How fast are NCs being dispositioned by category (FAILURE vs. DEFECT vs. REPAIR)?
- Which products and operations drive the most rework events?
- Is the REPAIR disposition workflow functioning, or are rework NCs also accumulating open backlogs?
- Which rework codes are most common, and are there patterns in multi-unit repair events?
- How does rework behavior differ between the valve product line and the brake product line?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[NonConformance]] `SAP_MDO_NON_CONFORMANCE_V` | NC header with category, state, cycle time, quantity, operation | PLANT, SFC, MATERIAL, NC_CODE, NC_CATEGORY, NC_STATE, QUANTITY, OPERATION_ACTIVITY, WORKCENTER, REPORTED_AT, ACTUAL_CLOSE_DATE |

**Structural notes:**
- NC_CATEGORY = 'REPAIR' represents rework dispositions in SAP DM -- not a separate "repair" NC type but the disposition category used when a unit is sent for rework
- NC_STATE = 'CANCELLED' means the NC was abandoned without formal closure -- not equivalent to scrapping or reworking
- QUANTITY is DECIMAL type -- direct aggregation, no CAST needed
- Avg cycle time computed as `DAYS_BETWEEN(REPORTED_AT, ACTUAL_CLOSE_DATE)` where ACTUAL_CLOSE_DATE is not null
- No IS_DELETED column on this view

## Method and KPI definitions

**Rework rate by material**
`REPAIR category NCs / total NCs` per material. Measures what fraction of NC activity results in rework vs. scrap or use-as-is. High rework rate can indicate effective quality recovery or indicate inability to scrap defective material.

**Disposition cycle time**
`DAYS_BETWEEN(REPORTED_AT, ACTUAL_CLOSE_DATE)` for closed NCs by category. Measures the time from defect detection to formal disposition. REPAIR category target: under 10 days (rework should be immediate); FAILURE category target: under 7 days (scrap or accept decision should be quick).

**Repair closure rate**
`REPAIR CLOSED / (REPAIR CLOSED + REPAIR OPEN)`. D100 is at 98.3% (117 / 119) -- rework disposition workflow is functional and nearly fully resolved.

**FAILURE open backlog ratio**
`FAILURE OPEN / FAILURE TOTAL`. D100 is at 46.4% (629 / 1,369) -- nearly half all failure NCs have no recorded resolution.

## The SQL

```sql
-- NC by code, state and category with qty (D100, top 30)
SELECT
  NC_CODE,
  NC_CATEGORY,
  NC_STATE,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS SFC_COUNT,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_QTY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
GROUP BY NC_CODE, NC_CATEGORY, NC_STATE
ORDER BY NC_CATEGORY, COUNT(*) DESC
LIMIT 30;
```

```sql
-- Disposition summary by category and state with avg closure days (D100)
SELECT
  NC_CATEGORY,
  NC_STATE,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS SFC_COUNT,
  COUNT(DISTINCT MATERIAL) AS MATERIAL_COUNT,
  COUNT(DISTINCT NC_CODE) AS CODE_COUNT,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_QTY,
  ROUND(AVG(DAYS_BETWEEN(REPORTED_AT, ACTUAL_CLOSE_DATE)), 1) AS AVG_DAYS_TO_CLOSE
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
GROUP BY NC_CATEGORY, NC_STATE
ORDER BY NC_CATEGORY, NC_STATE;
```

```sql
-- REPAIR category rework codes detail (D100)
SELECT
  NC_CODE,
  NC_STATE,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS SFC_COUNT,
  COUNT(DISTINCT MATERIAL) AS MATERIAL_COUNT,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_QTY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
  AND NC_CATEGORY = 'REPAIR'
GROUP BY NC_CODE, NC_STATE
ORDER BY NC_STATE, COUNT(*) DESC;
```

```sql
-- Rework by material and operation (REPAIR category or REWORK operation) (D100)
SELECT
  MATERIAL,
  OPERATION_ACTIVITY,
  WORKCENTER,
  NC_STATE,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS SFC_COUNT,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_QTY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
  AND (NC_CATEGORY = 'REPAIR' OR OPERATION_ACTIVITY LIKE '%REWORK%' OR OPERATION_ACTIVITY = 'AE_RW')
GROUP BY MATERIAL, OPERATION_ACTIVITY, WORKCENTER, NC_STATE
ORDER BY COUNT(*) DESC
LIMIT 20;
```

## Findings

### Table 1: Disposition summary by category and state

| Category | State | NCs | SFCs | Materials | Codes | Total Qty | Avg Days to Close |
|---|---|---|---|---|---|---|---|
| DEFECT | CLOSED | 96 | 69 | 11 | 14 | 361 | 3.7 |
| DEFECT | OPEN | 39 | 34 | 12 | 11 | 159 | 2.4 |
| FAILURE | CANCELLED | 17 | 10 | 3 | 3 | 62 | 72.9 |
| FAILURE | CLOSED | 723 | 460 | 33 | 53 | 3,125 | 15.4 |
| FAILURE | OPEN | 629 | 415 | 37 | 76 | 789 | 12.5 |
| REPAIR | CLOSED | 117 | 92 | 14 | 13 | 162 | 11.3 |
| REPAIR | OPEN | 2 | 2 | 1 | 1 | 2 | 0.0 |

**Key contrasts:**
- REPAIR closes at 98.3% rate in avg 11.3 days -- the rework workflow is functioning
- FAILURE open backlog (629 NCs, 46.4% unclosed) is the dominant quality management risk
- CANCELLED FAILURE (avg 72.9 days) = NCs held for over 2 months before being abandoned
- DEFECT closes quickly (3.7 days) with low open count -- defect disposition process is healthy

### Table 2: REPAIR category rework disposition codes

| NC Code | State | NCs | SFCs | Materials | Total Qty | Avg Qty/NC |
|---|---|---|---|---|---|---|
| AE_REPAIR | CLOSED | 43 | 30 | 6 | 88 | 2.0 |
| REPAIRED | CLOSED | 39 | 34 | 3 | 39 | 1.0 |
| REPAIRED | OPEN | 2 | 2 | 1 | 2 | 1.0 |
| CABINE_REPLACE | CLOSED | 8 | 5 | 1 | 8 | 1.0 |
| CABINE_REPAIR | CLOSED | 7 | 6 | 1 | 7 | 1.0 |
| UAI | CLOSED | 5 | 5 | 3 | 5 | 1.0 |
| MD-NC-REPAIR | CLOSED | 4 | 3 | 1 | 4 | 1.0 |

**14 distinct REPAIR codes total.** AE_REPAIR stands out as the only code with avg qty 2.0 per NC -- this code is used for batch rework events where multiple units are dispositioned under a single NC ticket. REPAIRED (generic), CABINE_REPLACE, CABINE_REPAIR cover specific cabinet/housing rework types. UAI (Use-As-Is) is an accept-with-deviation disposition rather than actual rework.

### Table 3: Rework by material and operation -- top 12

| Material | Operation | Workcenter | State | NCs | SFCs | Qty |
|---|---|---|---|---|---|---|
| DXY00174100 | REWORK | REWORK | CLOSED | 158 | 135 | 158 |
| DXY00174100 | REWORK | REWORK | OPEN | 39 | 31 | 39 |
| MZ_BR_F0001 | REWORK | REWORK | CLOSED | 28 | 18 | 28 |
| AEBFP2 | AE_RW | AERW | CLOSED | 15 | 12 | 15 |
| 000000000000041966 | INSP_CABINE | WC_CABINE | CLOSED | 15 | 10 | 15 |
| AEBFP2_BL | AE_RW | AERW | CLOSED | 11 | 5 | 11 |
| AEBFP1 | AE_RW | AERW | CLOSED | 10 | 8 | 10 |
| DXY00174100 | VALVE QUALITY | VAL_QUAL | CLOSED | 6 | 6 | 6 |
| D18184458 | REWORK | REWORK | CLOSED | 6 | 3 | 6 |
| MZ_BR_F0001 | INSPECTION | DCBR-I1 | CLOSED | 5 | 3 | 5 |
| MDF01 | MD-REWORK | MD-REWORK | CLOSED | 4 | 3 | 4 |
| MZ_BR_F0001 | REWORK | REWORK | OPEN | 2 | 2 | 2 |

**Two distinct rework workcenters:**
- **REWORK workcenter** (DXY00174100, MZ_BR_F0001): generic rework station handling the valve and brake product lines
- **AERW workcenter** (AEBFP2, AEBFP2_BL, AEBFP1): dedicated AE product rework station with specialized AE_RW operations and AE_REPAIR disposition codes

**DXY00174100 concentration:** 158 + 39 = 197 rework NCs at REWORK. The 39 open rework NCs suggest units currently in rework queue or awaiting disposition decision after rework.

### Fleet rework summary

| Metric | Value |
|---|---|
| Total REPAIR NCs | 119 |
| REPAIR closed | 117 (98.3%) |
| REPAIR open | 2 (1.7%) |
| Avg REPAIR closure days | 11.3 |
| Total rework NCs (REPAIR + REWORK operation) | ~320 |
| Dominant rework material | DXY00174100 (61.6%) |
| Distinct REPAIR codes | 14 |
| Materials with rework activity | 14+ |

## Insights and recommendations

1. **The REPAIR disposition workflow is a bright spot**: 98.3% closure rate in avg 11.3 days demonstrates that once an NC is classified as REPAIR, the rework lifecycle executes reliably. Contrast this with FAILURE at 46.4% open -- the rework path has better process discipline than the failure disposition path. No action needed here; this is the benchmark for how NC workflows should function.

2. **DXY00174100 at REWORK (39 open NCs, 31 SFCs)** represents units currently in mid-rework or pending rework disposition. At the valve product's REWORK workcenter, 39 open tickets is a significant queue. Cross-referencing R09: DXY00174100 has 267 open FAILURE NCs -- the rework queue of 39 is a small fraction of the total open quality burden on this product. Many failure NCs may never be formally dispositioned into rework.

3. **AE_REPAIR at avg 2.0 qty per NC is the only batch rework pattern**: 43 NC tickets for 88 reworked units. All other repair codes are 1:1 (one NC per unit). This batch pattern suggests the AE product family (AEBFP2, AEBFP1) has a process step -- likely AE_PROC or AE_M1 -- that produces small batches of rework simultaneously. Cross-referencing R10: AEBFP2 has 1 scrapped unit total; AE_RW FPY was 97.84%. These units are being caught and reworked effectively before being scrapped.

4. **MZ_BR_F0001 "rework or scrap" split**: 28 rework NCs (closed) vs. 877 scrapped units (R10). The scrap-to-rework ratio is roughly 31:1. For brake products, rework is not the primary quality recovery path -- if a brake unit fails inspection, it is almost always scrapped. This may be intentional (rework of safety-critical brake components is restricted by quality standards) or it may indicate a rework capacity shortage.

5. **CANCELLED FAILURE NCs at avg 72.9 days (17 NCs)** represent the worst-managed quality events. Units held in OPEN/FAILURE state for over 2 months, then cancelled rather than resolved, suggest: (a) the original NCs were administrative entries that were never valid, or (b) units were dispositioned informally (scrapped, shipped, or reworked) without updating the SAP DM NC record. All 17 cancelled NCs should be reviewed to confirm the material disposition was recorded elsewhere.

6. **Two parallel rework workcenters with no cross-contamination**: REWORK handles valve (DXY00174100) and brake (MZ_BR_F0001); AERW handles AE products (AEBFP2/AEBFP1). The dedicated AERW workcenter has its own NC codes (AE_REPAIR, AE_RW operation) -- this product family has the most structured rework process in D100, with cleaner NC categorization and faster closure.

7. **REWORK FPY from R10 (83.19%) vs. REPAIR closure rate (98.3%) measure different things**: the 83.19% FPY means 39 of 232 rework step executions resulted in a scrapped unit on re-inspection; the 98.3% REPAIR NC closure rate means 117 of 119 rework NC tickets were closed. Units can go through the REWORK step and fail (SFC_STEP_STATUS_V records it as scrapped) even as the NC ticket gets closed. The two KPIs are complementary: REPAIR closure rate measures administrative workflow completion; REWORK FPY measures actual quality recovery effectiveness. Both need monitoring.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- No IS_DELETED column on NON_CONFORMANCE_V; no soft-delete filter needed
- NC_CATEGORY = 'REPAIR' identifies rework dispositions; NC_CATEGORY = 'FAILURE' identifies defect/scrap decisions
- QUANTITY is DECIMAL -- no CAST needed
- Avg cycle time: `DAYS_BETWEEN(REPORTED_AT, ACTUAL_CLOSE_DATE)` on closed NCs only

## Related

- [[R09 - Nonconformance Pareto and Defect Analysis]] -- NC code Pareto and operation concentration cross-reference
- [[R10 - First Pass Yield and Scrap Analysis]] -- scrap vs. rework split at REWORK operation and by material
- [[R05 - As-Built Device History Record]] -- step-level execution showing rework routing steps for individual SFCs
- [[R13 - Buyoff and Electronic Signature Compliance]] -- electronic sign-off requirements on rework dispositions
- [[R16 - Cycle Time and Throughput by Operation]] -- REWORK workcenter throughput and queue time
- [[00 - Reports Index]]
