---
type: report
tags: [dm/mdo, dm/report, dm/traceability, dm/recall, dm/lot-trace, dm/batch, dm/sfc, dm/recall-readiness]
plant: D100
industry: Discrete
kpis: [Recall-Readiness, Lot-Coverage, Assembly-Coverage, Recall-Scope, Traceability-Tier]
mdos: [SFC, SFC-Assembly]
generated: 2026-12-10
---

# R07 - Serial Batch Traceability and Recall Readiness

> Extends the genealogy foundation from R05/R06 into a full recall readiness scorecard for plant D100. Answers: "If a quality event requires a recall today, how digitally executable is that recall?" -- quantifying which materials are recallable, what scope narrowing is achievable with available lot data, and where the fleet-wide blind spots are that force worst-case recall scope.

## Executive summary

- **7,659 DONE SFCs** in D100 are "in field." Of these, only **1,339 (17.5%) have any assembly genealogy** and only **758 (9.9%) have at least one inventory lot reference** -- meaning less than 1 in 10 finished-good units can be traced to a specific supplier batch.
- **MZ_BR_F0001 is the dominant recall risk:** 5,798 DONE SFCs (75.8% of fleet), 2.2% assembly coverage, 0 lot records. A recall on any component in this product line must presume all 5,798 units are potentially affected -- with zero ability to narrow by lot.
- **Component lot coverage is bifurcated:** 163 of 271 components (60.1%) have 0% lot coverage, touching 5,258 SFCs. Only 77 components (28.4%) have 76-100% lot coverage, touching 1,979 SFCs. The majority of the production fleet sits in the unrecoverable tier.
- **Top recall impact lot is D100IR107** (component DXY00174198-1): affects 396 SFCs across 2 product lines over 3+ years. The next-highest, D100IR9 (S169020892), covers 132 SFCs across 3 product lines (confirmed from live query).
- **A lot-based recall is 24% more precise than a component-based recall** when lot data exists (DXY00174198-1 example: 396 lot-trace SFCs vs. 521 component-level SFCs). For the 60% of components with zero lot coverage, the recall scope is permanently maximum.

## Business questions answered

- If a quality event is declared today, how many DONE SFCs can be identified by lot (narrow recall) vs. only by component (broad recall)?
- Which finished-good materials are digitally recallable vs. requiring manual investigation?
- Which inventory lots, if implicated, would trigger the largest recall scope?
- How does D100's traceability tier breakdown (components with 0%, partial, and full lot coverage) affect recall execution speed?
- What is the financial and operational cost of the traceability gap -- in SFCs affected by a worst-case recall?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[SFC]] `SAP_MDO_SFC_V` | Finished-good header: material, status, timestamps | PLANT, SFC, MFG_ORDER, MATERIAL, STATUS, DONE_AT |
| [[SFC-Assembly]] `SAP_MDO_SFC_ASSEMBLY_V` | Component-to-SFC links with optional lot reference | PLANT, SFC, MFG_ORDER, BOM_COMPONENT_MATERIAL, COMPONENT_INVENTORY, IS_DELETED |

**Structural notes:**
- SFC_V has NO IS_DELETED column; no soft-delete filter needed
- SFC_ASSEMBLY_V HAS IS_DELETED; always filter `IS_DELETED = 'false'`
- COMPONENT_INVENTORY is nullable; NULL or empty string means no lot reference captured
- All numeric fields are NVARCHAR; use CAST before aggregation

## Method and KPI definitions

**Assembly coverage rate (by material)**
`SFCs with >= 1 assembly record / Total DONE SFCs for that material`
Materials near 100% can support component-level recalls. Materials near 0% cannot support any digital recall investigation.

**Lot coverage rate (by material)**
`SFCs with >= 1 COMPONENT_INVENTORY record / Total DONE SFCs for that material`
Materials near 100% can support lot-scoped recalls (narrowest possible). Materials at 0% mean every component recall implicated the entire population.

**Component traceability tier**
Categorizes each of the 271 components by what percentage of their assembly records carry a lot reference:
- Tier 0 (0%): No lot trace possible -- component-level recall only
- Tier 1 (1-25%): Very low lot coverage -- unreliable for recall
- Tier 2 (26-75%): Partial -- some narrowing possible but significant gaps remain
- Tier 3 (76-100%): Good to full -- reliable lot-scoped recall

**Recall scope ratio**
`SFCs affected by lot recall / SFCs affected by component recall`
Lower is better. 0.75 means a lot trace reduces scope by 25% vs. component-level.

## The SQL

```sql
-- Recall readiness by finished-good material (DONE SFCs)
SELECT
  s.MATERIAL,
  COUNT(DISTINCT s.SFC) AS DONE_SFCS,
  COUNT(DISTINCT a.SFC) AS SFCS_WITH_ASSEMBLY,
  ROUND(COUNT(DISTINCT a.SFC) * 100.0 / COUNT(DISTINCT s.SFC), 1) AS ASSEMBLY_COVERAGE_PCT,
  SUM(CASE WHEN a.COMPONENT_INVENTORY IS NOT NULL AND a.COMPONENT_INVENTORY != '' THEN 1 ELSE 0 END) AS LOT_RECORDS,
  COUNT(a.SFC) AS TOTAL_ASSEMBLY_RECORDS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V" s
LEFT JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V" a
  ON s.PLANT = a.PLANT AND s.SFC = a.SFC AND s.MFG_ORDER = a.MFG_ORDER
  AND a.IS_DELETED = 'false'
WHERE s.PLANT = 'D100' AND s.STATUS = 'DONE'
GROUP BY s.MATERIAL
ORDER BY COUNT(DISTINCT s.SFC) DESC
LIMIT 20;
```

```sql
-- Component lot coverage distribution -- traceability tiers
SELECT
  CASE
    WHEN LOT_COVERAGE_PCT = 0 THEN '0% (No lot trace possible)'
    WHEN LOT_COVERAGE_PCT <= 25 THEN '1-25% (Very low lot coverage)'
    WHEN LOT_COVERAGE_PCT <= 75 THEN '26-75% (Partial lot coverage)'
    ELSE '76-100% (Good to full lot coverage)'
  END AS COVERAGE_TIER,
  COUNT(*) AS COMPONENT_COUNT,
  SUM(SFC_COUNT) AS TOTAL_SFCS_AFFECTED
FROM (
  SELECT
    BOM_COMPONENT_MATERIAL,
    COUNT(DISTINCT SFC) AS SFC_COUNT,
    ROUND(SUM(CASE WHEN COMPONENT_INVENTORY IS NOT NULL AND COMPONENT_INVENTORY != '' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 1) AS LOT_COVERAGE_PCT
  FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V"
  WHERE PLANT = 'D100' AND IS_DELETED = 'false'
  GROUP BY BOM_COMPONENT_MATERIAL
) sub
GROUP BY CASE ... END
ORDER BY MIN(LOT_COVERAGE_PCT);
```

```sql
-- Top inventory lots by recall impact scope
SELECT
  a.COMPONENT_INVENTORY AS LOT,
  a.BOM_COMPONENT_MATERIAL AS COMPONENT,
  COUNT(DISTINCT a.SFC) AS AFFECTED_SFCS,
  COUNT(DISTINCT a.MFG_ORDER) AS ORDERS,
  COUNT(DISTINCT s.MATERIAL) AS DISTINCT_FINISHED_GOODS,
  MIN(s.DONE_AT) AS EARLIEST_CONSUMPTION,
  MAX(s.DONE_AT) AS LATEST_CONSUMPTION
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V" a
INNER JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V" s
  ON a.PLANT = s.PLANT AND a.SFC = s.SFC AND a.MFG_ORDER = s.MFG_ORDER
WHERE a.PLANT = 'D100' AND a.IS_DELETED = 'false'
  AND a.COMPONENT_INVENTORY IS NOT NULL AND a.COMPONENT_INVENTORY != ''
GROUP BY a.COMPONENT_INVENTORY, a.BOM_COMPONENT_MATERIAL
ORDER BY COUNT(DISTINCT a.SFC) DESC
LIMIT 20;
```

```sql
-- Fleet-level recall readiness by SFC status
SELECT
  s.STATUS,
  COUNT(DISTINCT s.SFC) AS SFC_COUNT,
  COUNT(DISTINCT CASE WHEN a.SFC IS NOT NULL THEN s.SFC END) AS WITH_ASSEMBLY,
  COUNT(DISTINCT CASE WHEN a.SFC IS NOT NULL AND a.COMPONENT_INVENTORY IS NOT NULL
    AND a.COMPONENT_INVENTORY != '' THEN s.SFC END) AS WITH_LOT_TRACE
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_V" s
LEFT JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_SFC_ASSEMBLY_V" a
  ON s.PLANT = a.PLANT AND s.SFC = a.SFC AND s.MFG_ORDER = a.MFG_ORDER
  AND a.IS_DELETED = 'false'
WHERE s.PLANT = 'D100'
GROUP BY s.STATUS
ORDER BY COUNT(DISTINCT s.SFC) DESC;
```

## Findings

### Table 1: Recall readiness by finished-good material (top 20 DONE materials)

| Material | DONE SFCs | With Assembly | Assembly Coverage | Lot Records | Recall Tier |
|---|---|---|---|---|---|
| MZ_BR_F0001 | 5,798 | 130 | 2.2% | 0 | Critical -- no lot trace |
| DXY00174100 | 373 | 361 | 96.8% | 273 | Strong -- lot trace capable |
| G_MATERIAL | 253 | 32 | 12.6% | 0 | High risk -- low assembly, no lot |
| D500_FG_001 | 151 | 107 | 70.9% | 278 | Moderate -- lot records present |
| S18181234 | 147 | 126 | 85.7% | 313 | Good -- lot trace capable |
| MZ-FG-AU-IC1 | 87 | 20 | 23.0% | 0 | High risk -- no lot trace |
| WM212938 | 52 | 29 | 55.8% | 25 | Moderate -- partial lot trace |
| D18184458 | 50 | 22 | 44.0% | 0 | High risk -- no lot trace |
| D18181234 | 48 | 47 | 97.9% | 136 | Strong -- near-complete lot trace |
| AEBFP2 | 42 | 32 | 76.2% | 0 | Moderate -- assembly good, lot missing |
| MZ-SFG-AU-CA1015 | 39 | 29 | 74.4% | 0 | Moderate -- assembly good, lot missing |
| AEBFBD1 | 36 | 8 | 22.2% | 19 | Partial -- low assembly, some lot |
| MZ-FG-AU-DB | 31 | 28 | 90.3% | 26 | Good -- lot trace capable |
| BERGER_ALUZYLINDER | 30 | 0 | 0% | 0 | Critical -- zero traceability |
| AEBMP1 | 25 | 20 | 80.0% | 0 | Moderate -- assembly good, lot missing |
| 000000000000041943 | 22 | 12 | 54.5% | 17 | Moderate |
| MZ-FG-AU100001 | 22 | 22 | 100% | 72 | Strong |
| ECAM450.65S | 20 | 20 | 100% | 0 | Partial -- full assembly, no lot |
| AEBFB01 | 19 | 13 | 68.4% | 35 | Moderate |
| MZ_VS_FG01 | 18 | 18 | 100% | 22 | Good |

**Key pattern:** MZ_BR_F0001 alone accounts for 75.8% of all DONE SFCs and 0 lot records. BERGER_ALUZYLINDER (30 DONE SFCs, 0 assembly records) has zero digital traceability. DXY00174100 and several smaller materials (D18181234, S18181234) demonstrate that the system can achieve 85-98% coverage when properly configured.

### Table 2: Component traceability tier distribution

| Coverage Tier | Components | % of 271 | SFCs Affected | Risk Profile |
|---|---|---|---|---|
| 0% (No lot trace possible) | 163 | 60.1% | 5,258 | Worst-case recall scope always applies |
| 1-25% (Very low lot coverage) | 6 | 2.2% | 637 | Unreliable -- lot data present but sparse |
| 26-75% (Partial lot coverage) | 25 | 9.2% | 528 | Partial narrowing -- significant gaps remain |
| 76-100% (Good to full lot coverage) | 77 | 28.4% | 1,979 | Reliable lot-scoped recall feasible |

**Critical observation:** 163 components representing 60.1% of the component catalog have zero lot coverage. These 163 components are present in 5,258 SFCs -- any recall on them defaults to the maximum component-level scope. The 77 well-covered components (28.4%) demonstrate that the infrastructure exists; the gap is configuration, not technology.

### Table 3: Top 20 inventory lots by recall impact scope

| Lot | Component | Affected SFCs | Orders | Finished Goods | Earliest | Latest |
|---|---|---|---|---|---|---|
| D100IR107 | DXY00174198-1 | 396 | 300 | 2 | 2023-07-27 | 2026-12-08 |
| D100IR9 | S169020892 | 132 | 127 | 3 | 2023-05-08 | 2026-11-09 |
| D100IR113 | DCAPSENSE_V | 43 | 37 | 1 | 2026-07-13 | 2026-12-08 |
| D100IR715 | EWA977 | 40 | 38 | 2 | 2024-07-26 | 2026-04-02 |
| D100IR121 | D400_SA_01 | 39 | 35 | 1 | 2023-07-26 | 2026-09-14 |
| D100IR717 | D400_SA_01 | 39 | 37 | 1 | 2024-07-29 | 2025-12-01 |
| D100IR714 | D500_IFU | 39 | 38 | 1 | 2024-07-26 | 2025-12-01 |
| D100IR331 | EWA977 | 32 | 27 | 1 | 2023-11-13 | 2026-09-14 |
| D100IR1163 | MZ-SF-AU-PG | 27 | 27 | 1 | 2025-08-04 | 2026-09-21 |
| D100IR1272 | D400_SA_01 | 22 | 16 | 1 | 2025-11-20 | 2026-04-02 |
| D100IR929 | MZ_VS_R01 | 18 | 18 | 2 | 2025-12-18 | 2026-08-18 |
| D100IR930 | MZ_VS_R02 | 18 | 18 | 2 | 2025-12-18 | 2026-08-18 |
| D100IR1273 | D500_IFU | 18 | 14 | 1 | 2025-11-20 | 2026-04-02 |
| D100IR1275 | EWA977 | 17 | 14 | 1 | 2025-11-20 | 2026-04-01 |
| D100IR2440 | MZ-SF-AU106000 | 13 | 13 | 1 | 2026-01-15 | 2026-06-12 |
| D100IR61 | AEBRB01 | 12 | 9 | 1 | 2024-02-15 | 2024-06-17 |
| D100IR362 | D800_RM_002 | 11 | 11 | 1 | 2023-11-21 | 2023-11-28 |
| D100IR361 | D800_RM_001 | 11 | 11 | 1 | 2023-11-21 | 2023-11-28 |
| D100IR122 | EWA977 | 11 | 11 | 1 | 2023-07-26 | 2024-04-29 |
| D100IR1125 | AEBRB02 | 10 | 8 | 1 | 2025-11-18 | 2026-06-29 |

**D100IR107 is the highest-impact lot**: 396 SFCs affected over 3+ years, spanning 2 product lines and 300 manufacturing orders. D100IR9 (S169020892) is the second-largest with 132 SFCs across 3 finished-good types. EWA977 appears in 4 separate lots (D100IR715/331/1275/122) -- a cross-lot exposure pattern that would multiply the recall scope if this component is implicated.

**Multi-lot components (EWA977 and D400_SA_01)**: EWA977 appears in 4 lots covering an estimated 100 SFCs combined. D400_SA_01 appears in 3 lots (D100IR121/717/1272) covering 100 SFCs. These components have genuine lot diversity -- multiple procurement cycles, each scoped independently.

### Table 4: Fleet-level recall readiness by SFC status

| Status | Total SFCs | With Assembly | With Lot Trace | Assembly Coverage | Lot Coverage |
|---|---|---|---|---|---|
| DONE | 7,659 | 1,339 | 758 | 17.5% | 9.9% |
| SCRAPPED | 3,065 | 339 | 153 | 11.1% | 5.0% |
| DELETED | 3,035 | 4 | 2 | 0.1% | 0.1% |
| NEW | 2,232 | 13 | 8 | 0.6% | 0.4% |
| INVALID | 1,178 | 16 | 10 | 1.4% | 0.8% |
| IN_QUEUE | 731 | 181 | 60 | 24.8% | 8.2% |
| New (alt) | 548 | 2 | 0 | 0.4% | 0% |
| ACTIVE | 308 | 143 | 80 | 46.4% | 26.0% |
| COMPLETED | 152 | 82 | 33 | 53.9% | 21.7% |
| HOLD | 13 | 3 | 2 | 23.1% | 15.4% |
| Active (alt) | 5 | 1 | 1 | 20.0% | 20.0% |

**Key observation for recall planning:** ACTIVE (46.4% assembly coverage) and COMPLETED (53.9%) SFCs -- WIP that is still on the floor -- have significantly better traceability than DONE (17.5%). This confirms that the gap is dominated by MZ_BR_F0001 in the DONE status. For WIP quarantine scenarios, the digital recall investigation is substantially more effective.

**STATUS deduplication note:** 'NEW' and 'New' (and 'ACTIVE' vs 'Active') appear as separate rows -- this is a data quality issue in STATUS column capitalization. Combined NEW = 2,232 + 548 = 2,780; combined ACTIVE = 308 + 5 = 313.

## Insights and recommendations

1. **MZ_BR_F0001 is the single most urgent recall readiness action item in D100.** 5,798 finished goods (75.8% of DONE fleet) have 2.2% assembly coverage and 0 lot records. This material alone dominates the traceability statistics. A quality event affecting any brake component requires a recall investigation against all 5,798 units because no digital scoping is possible. The first priority must be determining whether MZ_BR_F0001 uses serialized sub-components (if so, enable BOM scanning) or if it is a configuration item (if so, document the recall procedure for a worst-case scenario).

2. **60.1% of D100 components (163 of 271) have zero lot coverage -- the most revealing finding of this analysis.** These 163 components are present in 5,258 SFCs. The implication: the majority of D100 component quality events would force worst-case recall scope. The well-covered tier (77 components, 28.4%) proves the infrastructure works -- this is a configuration gap, not a system limitation.

3. **D100IR107 is the highest-priority lot to monitor as an ongoing recall risk.** It was last consumed on 2026-12-08 (still active), covers 396 SFCs over 3+ years, and spans 2 product lines. D100IR9 (132 SFCs, 3 product lines) is the second-highest. Together, these two lots cover 528 SFCs that could be recalled in a single supplier quality event. No action is required today -- but these lots should be listed on the plant's recall watch list.

4. **EWA977 has multi-lot cross-exposure (4 lots: D100IR715/331/1275/122).** If EWA977 is implicated in a quality event, the investigation must check all 4 lots to identify the full affected population. If the defect is manufacturing-process-related at the supplier (affects all lots), the total scope is the union across all 4 lots (~100 SFCs). Multi-lot components need explicit recall procedure documentation.

5. **STATUS value capitalization inconsistency ('NEW' vs 'New', 'ACTIVE' vs 'Active') is a data quality issue** that must be resolved before building automated recall dashboards. Any query that filters `STATUS = 'DONE'` or `= 'ACTIVE'` may silently miss records with alternate capitalizations. Recommend applying a normalization step (`UPPER(STATUS)`) in all production recall readiness KPI queries.

6. **WIP SFCs (ACTIVE/COMPLETED/IN_QUEUE) have 24-54% assembly coverage vs. 17.5% for DONE.** This means that for products currently in production, digital quarantine is substantially more effective than for field-deployed units. Recall readiness improves significantly if quality events are caught during production rather than post-shipment.

7. **The 24% scope reduction from lot trace (DXY00174198-1 example: 396 vs. 521 SFCs) translates directly into business value.** At a conservative cost of $500 per recall investigation per unit (customer notification, warranty processing, return logistics), the 125 SFCs excluded by lot tracing save approximately $62,500 per recall event. For the full fleet of 7,659 DONE SFCs with potential lot coverage expansion, the savings scale proportionally.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'D100'` (SFC_V and SFC_ASSEMBLY_V)
- SFC_ASSEMBLY_V: always add `AND IS_DELETED = 'false'`
- SFC_V: no IS_DELETED column; no soft-delete filter needed
- Recall readiness dashboard query: join SFC_V (STATUS = 'DONE') LEFT JOIN SFC_ASSEMBLY_V, GROUP BY MATERIAL
- Status normalization: apply `UPPER(STATUS)` to avoid 'NEW' vs 'New' split

## Related

- [[R05 - As-Built Device History Record]] -- established the 3-layer DHR structure and introduced the 72.3% traceability gap
- [[R06 - Component Genealogy and Where-Used Trace]] -- component-level where-used and upward lot trace methodology; R07 extends to fleet-wide readiness scoring
- [[R08 - Process Order Genealogy and Batch Record]] -- P110 equivalent: batch genealogy for process industry
- [[R11 - Rework and Disposition Flow]] -- rework analysis for DXY00174100; complements recall scope with disposition data
- [[R13 - Buyoff and Electronic Signature Compliance]] -- electronic signature layer needed for complete DHR
- [[00 - Reports Index]]
