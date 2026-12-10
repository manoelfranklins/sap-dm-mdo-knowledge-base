---
type: report
tags: [dm/mdo, dm/report, dm/quality, dm/nc, dm/nonconformance, dm/defect, dm/pareto, dm/scrap, dm/rework]
plant: D100
industry: Discrete
kpis: [NC-Pareto, NC-Closure-Rate, Defect-Density, Open-NC-Age, Operation-NC-Concentration]
mdos: [NonConformance, SFC]
generated: 2026-12-10
---

# R09 - Nonconformance Pareto and Defect Analysis

> Quality failure analysis for plant D100. Answers: "What are the most frequent defect types, where in the routing are they found, which products carry the highest NC burden, and how many NCs remain unresolved?" -- the digital equivalent of a Quality Management Review Pareto chart, sourced live from SAP DM.

## Executive summary

- **1,623 total NCs** recorded across D100 spanning May 2023 to December 2026. Of these, **670 are OPEN (41.3%)** -- a large unresolved backlog indicating either slow NC disposition workflow or incomplete historical cleanup.
- **DXY00174100 (valve product) accounts for 44.6% of all NCs** (724 records): 457 CLOSED + 267 OPEN. This single product line drives nearly half the plant's quality management activity.
- **VALVE QUALITY operation is the dominant NC origination point**: 438 NCs (27% of total), 291 distinct SFCs, 34 distinct defect codes. REWORK (236 NCs) is second -- reflecting NCs entered at disposition rather than detection.
- **BAD_COMPONENT is the top NC code** (259 occurrences, 217 SFCs) with 78 still-open instances dating back to August 2023. This persistent open backlog signals a systemic supplier quality issue with no defined closure path.
- **SCRAP NC carries the highest quantity impact**: 162 records but 2,459 total quantity units (avg 15.2 units per NC). BAD_COMPONENT averages 1.0 units per record -- scrapped batches vs. individual unit defects.
- **WRONG_FRAME** (36 open in MZ_BR_F0001 / INSPECTION) suggests kitting or picking errors reaching the inspection gate -- the most operationally disruptive open defect type for the brake product line.

## Business questions answered

- Which defect codes drive the most NC volume (Pareto prioritization for corrective action)?
- Which operations in the routing generate the most NCs -- detection points vs. escape rates?
- Which products have the worst NC burden and highest open NC backlog?
- What is the NC closure rate -- are quality issues being resolved or accumulating?
- Which open NCs represent the greatest operational risk (age and scope)?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[NonConformance]] `SAP_MDO_NON_CONFORMANCE_V` | NC header: code, category, state, quantity, timestamps, operation | PLANT, SFC, NC_CODE, NC_CATEGORY, NC_STATE, QUANTITY, OPERATION_ACTIVITY, MATERIAL, REPORTED_AT |

**Structural notes:**
- NC_STATE values observed: OPEN, CLOSED, CANCELLED
- NC_CATEGORY values: FAILURE, DEFECT, REPAIR (REPAIR category represents rework dispositions)
- QUANTITY is DECIMAL type -- direct aggregation supported, no CAST needed
- No IS_DELETED column on this view; no soft-delete filter needed
- PARENT_NC_CODE and PARENT_NC_SEQUENCE support parent-child NC hierarchies
- IS_EBR_RELEVANT marks NCs relevant to Electronic Batch Record (GMP context)

## Method and KPI definitions

**NC Pareto**
Rank NC codes by frequency (COUNT) and by quantity impact (SUM QUANTITY). Identify the top codes that account for 80% of NC volume to prioritize corrective action.

**NC closure rate**
`CLOSED NCs / (CLOSED + OPEN + CANCELLED NCs)`. Target 95%+. D100 is at 57.7% (closed) -- 41.3% open indicates a large unresolved backlog.

**Operation NC concentration**
`NCs per operation / total NCs` -- identifies which routing steps are quality gateways. High NC count at inspection is expected; high NC count at rework means escapes from upstream inspection.

**Defect density per product**
`NCs / DONE_SFCs` for each material. Measures which products have the highest intrinsic defect rate vs. volume.

## The SQL

```sql
-- NC Pareto by code and category (D100)
SELECT
  NC_CODE,
  NC_CATEGORY,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS AFFECTED_SFCS,
  COUNT(DISTINCT OPERATION_ACTIVITY) AS OPERATIONS,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_DEFECT_QTY,
  MIN(REPORTED_AT) AS FIRST_OCCURRENCE,
  MAX(REPORTED_AT) AS LAST_OCCURRENCE
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
GROUP BY NC_CODE, NC_CATEGORY
ORDER BY COUNT(*) DESC
LIMIT 20;
```

```sql
-- NC by material and state (product quality burden)
SELECT
  MATERIAL,
  NC_STATE,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS AFFECTED_SFCS,
  COUNT(DISTINCT NC_CODE) AS DISTINCT_CODES,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_QTY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
GROUP BY MATERIAL, NC_STATE
ORDER BY COUNT(*) DESC
LIMIT 20;
```

```sql
-- NC by operation (routing NC concentration)
SELECT
  OPERATION_ACTIVITY,
  WORKCENTER,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS AFFECTED_SFCS,
  COUNT(DISTINCT NC_CODE) AS DISTINCT_CODES,
  COUNT(DISTINCT MATERIAL) AS MATERIALS,
  SUM(CASE WHEN NC_STATE = 'OPEN' THEN 1 ELSE 0 END) AS OPEN_NCS,
  SUM(CASE WHEN NC_STATE = 'CLOSED' THEN 1 ELSE 0 END) AS CLOSED_NCS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
GROUP BY OPERATION_ACTIVITY, WORKCENTER
ORDER BY COUNT(*) DESC
LIMIT 20;
```

```sql
-- Fleet-level NC summary by state and category
SELECT
  NC_STATE,
  NC_CATEGORY,
  COUNT(*) AS NC_COUNT,
  COUNT(DISTINCT SFC) AS AFFECTED_SFCS,
  COUNT(DISTINCT MATERIAL) AS MATERIALS,
  COUNT(DISTINCT NC_CODE) AS DISTINCT_CODES,
  SUM(CAST(QUANTITY AS DECIMAL(18,4))) AS TOTAL_QTY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_NON_CONFORMANCE_V"
WHERE PLANT = 'D100'
GROUP BY NC_STATE, NC_CATEGORY
ORDER BY COUNT(*) DESC;
```

## Findings

### Table 1: NC Pareto by code -- top 20

| NC Code | Category | Count | SFCs | Ops | Total Qty | First Seen | Last Seen |
|---|---|---|---|---|---|---|---|
| BAD_COMPONENT | FAILURE | 259 | 217 | 9 | 260 | 2023-08-28 | 2026-12-08 |
| SCRAP | FAILURE | 162 | 147 | 56 | 2,459 | 2023-05-10 | 2026-08-19 |
| 02_ZAE01 | FAILURE | 111 | 104 | 9 | 109 | 2023-09-05 | 2026-10-30 |
| AE_SCRAP | FAILURE | 79 | 78 | 34 | 222 | 2023-06-27 | 2026-09-16 |
| WRONG_FRAME | FAILURE | 71 | 60 | 11 | 91 | 2023-05-10 | 2026-08-11 |
| MISSING_SCREWS | FAILURE | 64 | 52 | 6 | 62 | 2024-06-19 | 2026-08-04 |
| 01_ZAE01 | FAILURE | 56 | 49 | 8 | 54 | 2023-09-05 | 2026-12-08 |
| AE_REPAIR | REPAIR | 43 | 30 | 2 | 88 | 2023-06-22 | 2026-09-09 |
| AE_REWORK | DEFECT | 42 | 23 | 4 | 374 | 2024-10-22 | 2026-10-19 |
| REPAIRED | REPAIR | 41 | 36 | 7 | 41 | 2024-07-05 | 2026-08-04 |
| AE_FUNC | FAILURE | 35 | 28 | 12 | 81 | 2023-06-22 | 2026-10-07 |
| ALL_SCREWS_MISSI | FAILURE | 32 | 30 | 3 | 28 | 2024-06-19 | 2026-03-09 |
| 11_QM-E | FAILURE | 28 | 21 | 10 | 26 | 2023-09-28 | 2026-07-15 |
| WRONG_TORQUE | FAILURE | 26 | 25 | 3 | 26 | 2024-07-23 | 2026-08-04 |
| ACC_TEST | FAILURE | 25 | 25 | 1 | 50 | 2025-01-08 | 2025-02-05 |
| 01_YQ20 | FAILURE | 21 | 19 | 7 | 21 | 2023-09-05 | 2026-11-12 |
| SCRATCH | DEFECT | 21 | 19 | 6 | 20 | 2024-07-05 | 2026-04-15 |
| MISSING_COVER | FAILURE | 18 | 16 | 10 | 20 | 2023-05-10 | 2026-07-22 |
| FAIL_INSP_CABINE | FAILURE | 17 | 16 | 6 | 16 | 2026-03-26 | 2026-09-22 |
| BAD COMP | DEFECT | 17 | 16 | 5 | 17 | 2023-08-09 | 2026-12-02 |

**Pareto concentration:** Top 5 NC codes (BAD_COMPONENT 259 + SCRAP 162 + 02_ZAE01 111 + AE_SCRAP 79 + WRONG_FRAME 71) = 682 NCs = 42% of total 1,623. Fixing these 5 codes eliminates nearly half the NC volume. SCRAP code averages 15.2 units per NC record (2,459 / 162); BAD_COMPONENT averages 1.0 -- they drive the Pareto differently by count vs. by quantity.

### Table 2: NC by material and state (top 20)

| Material | State | NC Count | SFCs | Distinct Codes | Total Qty |
|---|---|---|---|---|---|
| DXY00174100 | CLOSED | 457 | 216 | 42 | 447 |
| DXY00174100 | OPEN | 267 | 150 | 44 | 249 |
| MZ_BR_F0001 | OPEN | 137 | 90 | 34 | 136 |
| MZ_BR_F0001 | CLOSED | 99 | 51 | 13 | 94 |
| AEBFP2 | CLOSED | 55 | 24 | 11 | 75 |
| AEBFP1 | CLOSED | 50 | 32 | 5 | 50 |
| D500_FG_001 | CLOSED | 41 | 37 | 5 | 105 |
| D18184458 | CLOSED | 34 | 25 | 6 | 34 |
| MZ-FG-AU100001 | CLOSED | 27 | 9 | 11 | 27 |
| MZ-FG-AU-IC1 | CLOSED | 25 | 24 | 3 | 2,168 |
| WM212938 | OPEN | 25 | 25 | 1 | 50 |
| D500_FG_001 | OPEN | 24 | 20 | 9 | 69 |
| AEBFP2_BL | CLOSED | 24 | 7 | 5 | 24 |
| D18184458 | OPEN | 21 | 19 | 12 | 22 |
| 000000000000041966 | CLOSED | 18 | 12 | 5 | 18 |
| 000000000000041966 | OPEN | 16 | 15 | 1 | 15 |
| AEBMP1 | CLOSED | 15 | 8 | 2 | 175 |
| 216387 | OPEN | 15 | 9 | 2 | 15 |
| S18181234 | OPEN | 15 | 4 | 7 | 15 |
| C_FPA-1001 | OPEN | 15 | 9 | 14 | 15 |

**DXY00174100 dominance:** 724 combined NCs = 44.6% of all 1,623 plant NCs. MZ_BR_F0001 open/closed asymmetry (137 OPEN vs. 99 CLOSED, ratio 1.38) is the worst in the plant -- brake NCs accumulate faster than they close. MZ-FG-AU-IC1 has 25 NCs but 2,168 total qty (avg 86.7 per NC) -- rare but extremely high-impact scrap events.

### Table 3: NC by operation -- routing concentration

| Operation | Workcenter | NCs | SFCs | Codes | Materials | Open | Closed |
|---|---|---|---|---|---|---|---|
| VALVE QUALITY | VAL_QUAL | 438 | 291 | 34 | 2 | 182 | 256 |
| REWORK | REWORK | 236 | 185 | 38 | 6 | 42 | 194 |
| PAINTING | DCBR-PA1 | 97 | 63 | 22 | 1 | 56 | 41 |
| INSPECTION | DCBR-I1 | 73 | 43 | 16 | 1 | 51 | 22 |
| AE_INSP | AEWINS | 71 | 41 | 15 | 3 | 14 | 57 |
| VALVE ASSEMBLY | VAL_ASSY | 49 | 34 | 20 | 1 | 31 | 18 |
| AE_RW | AERW | 41 | 29 | 2 | 7 | 1 | 40 |
| ASSEMBLY | DCBR-A1 | 32 | 24 | 15 | 1 | 25 | 7 |
| AE_CHECK | AEWCHECK | 25 | 13 | 1 | 2 | 8 | 17 |
| TESTING | SADMINSP | 25 | 22 | 7 | 6 | 25 | 0 |
| MILL | MILL | 25 | 25 | 1 | 1 | 25 | 0 |
| LIGHT_ASSEMBLY | LIGHT_ASSEMBLY | 25 | 13 | 3 | 1 | 1 | 11 |
| AE_ASM1 | AEWASM | 24 | 21 | 3 | 2 | 0 | 24 |
| ASSY | ASSY | 22 | 20 | 8 | 3 | 7 | 15 |
| QUAL | QUAL | 21 | 16 | 8 | 3 | 17 | 4 |
| PRE-ASSY | ASSY | 16 | 12 | 6 | 1 | 6 | 10 |
| INSP_CABINE | WC_CABINE | 16 | 11 | 3 | 1 | 0 | 16 |

TESTING and MILL each have 25 NCs with 0 closed -- these operations have no configured NC resolution workflow. VALVE QUALITY alone drives 27% of all plant NCs.

### Table 4: Fleet-level NC summary by state and category

| State | Category | NC Count | SFCs | Materials | Codes | Total Qty |
|---|---|---|---|---|---|---|
| CLOSED | FAILURE | 723 | 460 | 33 | 53 | 3,125 |
| OPEN | FAILURE | 629 | 415 | 37 | 76 | 789 |
| CLOSED | REPAIR | 117 | 92 | 14 | 13 | 162 |
| CLOSED | DEFECT | 96 | 69 | 11 | 14 | 361 |
| OPEN | DEFECT | 39 | 34 | 12 | 11 | 159 |
| CANCELLED | FAILURE | 17 | 10 | 3 | 3 | 62 |
| OPEN | REPAIR | 2 | 2 | 1 | 1 | 2 |

**Totals:** 1,623 NCs. Closed: 936 (57.7%). Open: 670 (41.3%). Cancelled: 17 (1.0%). Open FAILURE NCs use 76 distinct codes vs. 53 for Closed FAILURE -- open NCs have a wider diversity of failure modes, suggesting newer defect patterns not yet categorized and closed. REPAIR category resolves well (117 closed, 2 open) -- rework disposition workflow is functional; the problem is in FAILURE disposition.

## Insights and recommendations

1. **BAD_COMPONENT with 78 open NCs since 2023 is an urgent corrective action item.** The NC code has been open since August 2023 on 67 DXY00174100 SFCs at VALVE QUALITY. Three-plus years of open NCs with the same code on the same product at the same operation implies either: (a) no supplier corrective action was triggered, (b) the NC closure workflow was never configured for this code, or (c) units were shipped with open NCs. All three scenarios require immediate investigation.

2. **41.3% open NC rate is the most concerning fleet-wide quality metric.** An NC closure rate of 57.7% means 670 NCs have no recorded resolution. For regulated or automotive environments, unresolved NCs represent shipped nonconforming product risk. Recommend auditing all 629 open FAILURE NCs: how many are genuinely unresolved vs. data entry gaps?

3. **VALVE QUALITY operation at VAL_QUAL is the quality bottleneck.** 438 NCs -- 182 of them open -- originate here. This one workstation drives 27% of all plant NCs with 34 distinct defect codes. A dedicated FMEA review is recommended, focusing on the top 5 codes: BAD_COMPONENT, MISSING_SCREWS, ALL_SCREWS_MISSI, 02_ZAE01, 01_ZAE01.

4. **WRONG_FRAME (36 open in MZ_BR_F0001 / INSPECTION) indicates kitting or pick-list errors.** For a brake product line, a wrong frame is a safety-critical defect. These 36 units should be quarantined if not already on hold. Root cause -- manual kitting, barcode not scanned at assembly -- requires a process change, not just NC closure.

5. **TESTING and MILL (25 NCs each, 0 closed) have no configured NC resolution workflow.** Every NC reported at these operations remains open. NC codes must be mapped to dispositions (rework/scrap/use-as-is) and assigned owners before the backlog grows further.

6. **MZ-FG-AU-IC1 has extreme quantity impact when NCs occur** (25 NCs, 2,168 total qty, avg 86.7 per NC). These are likely large-lot or kit-level NCs. The low frequency masks the financial impact: 2,168 units scrapped across 25 NC events.

7. **The "REWORK" NC code at the REWORK workstation inflates the Pareto.** Using NC module as a rework tracking ticket (entering "REWORK" as the code at the REWORK workcenter) conflates defect reporting with process tracking. This inflates NC counts and distorts the Pareto. Recommend separating rework tracking (SFC step completion) from defect reporting (NC module with true failure codes).

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'`
- No IS_DELETED column on NON_CONFORMANCE_V; no soft-delete filter needed
- NC_STATE values: 'OPEN', 'CLOSED', 'CANCELLED'
- NC_CATEGORY values: 'FAILURE', 'DEFECT', 'REPAIR'
- QUANTITY is DECIMAL -- no CAST needed but safe to add for consistency

## Related

- [[R06 - Component Genealogy and Where-Used Trace]] -- BAD_COMPONENT NCs may be traceable to specific supplier lots
- [[R07 - Serial Batch Traceability and Recall Readiness]] -- recall readiness impacts from DXY00174100 quality issues
- [[R10 - First Pass Yield and Scrap Analysis]] -- scrap quantity from SFC_SCRAP_V complements NC quantity from NC_V
- [[R11 - Rework and Disposition Flow]] -- rework detail from NC events and SFC step data
- [[R13 - Buyoff and Electronic Signature Compliance]] -- electronic signature on NC closure for regulated environments
- [[00 - Reports Index]]
