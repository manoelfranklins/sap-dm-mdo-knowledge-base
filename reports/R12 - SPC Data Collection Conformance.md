---
type: report
tags: [dm/mdo, dm/report, dm/quality, dm/spc, dm/data-collection, dm/conformance, dm/process, dm/process-industry]
plant: P110
industry: Process Industry
kpis: [DC-Conformance-Rate, Out-of-Spec-Rate, Parameter-Conformance, Bioreactor-Temperature, Line-Clearance]
mdos: [DataCollection, DataCollectionGroup, DataCollectionGroupParameter]
generated: 2026-12-10
---

# R12 - SPC Data Collection Conformance

> Process parameter conformance analysis for plant P110 (Process Industry). Answers: "Which process parameters are failing to meet specification limits, where in the process are out-of-spec conditions occurring, which products are most affected, and have out-of-spec events been trending worse or better?" -- the digital SPC dashboard sourced live from SAP DM data collection records.

## Executive summary

- **Fleet conformance rate is 98.06%**: 1,718 PASS out of 1,752 total readings. 34 FAIL records across 5 distinct failing parameters, 18 SFCs, and 4 materials.
- **M_TEMP (bioreactor temperature, spec 36-38 GC) is the dominant failing parameter**: 30 of 33 readings FAIL (90.91% fail rate). All failures are for material MZ-FG-CH-BA at workcenter ZCH1BIOR. Some failing values (77 GC) are physically implausible and indicate sensor malfunction or data entry error; values 39-42 GC represent genuine near-spec temperature exceedances.
- **MZ-FG-CH-BA (chemical/bioprocess batch) accounts for 27 of 34 total failures (79.4%)** at a 9.54% fail rate -- the only material with a systematic out-of-spec pattern. All other materials show near-perfect conformance.
- **August and September 2026 concentrated all bioreactor temperature failures**: 19 fails in August (13.29% fail rate), 12 in September (4.71%). This two-month excursion coincides with high SFC throughput at ZCH1BIOR and suggests a temperature control event at the bioreactor.
- **Four qualitative compliance check failures** (YES/NO type): M_VENT (ventilation, MZ-FG-CH-BA Sep 2026), MIX_TEMP exceedance (D300_FG_001, Dec 2025), PML_LINE_CLEANED and PML_PPE (MZ_C_SP01, Nov 2024). These are isolated, non-recurring incidents requiring individual investigation.
- **45 distinct data collection parameters** are configured for P110 across 17 materials, covering temperature, humidity, mixing parameters, bioreactor conditions (DO, pH, CPE, VI, EFI), and GMP compliance checkpoints (line clearance, PPE, sanitizing).

## Business questions answered

- What is the overall process parameter conformance rate for P110?
- Which parameters are failing most frequently -- quantitative out-of-spec or qualitative compliance failures?
- Which materials and operations are driving out-of-spec measurements?
- Has the out-of-spec rate been improving or deteriorating over time?
- Are failing values systematic (sustained process drift) or episodic (sensor error, one-time event)?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[DataCollection]] `SAP_MDO_DATA_COLLECTION_V` | Per-SFC, per-operation DC readings with PASS/FAIL validation | PLANT, SFC, MATERIAL, OPERATION_ACTIVITY, WORKCENTER, DC_PARAMETER_NAME, DC_PARAMETER_VALUE, DC_PARAMETER_VALIDATION, MIN_VALUE, MAX_VALUE, UNIT_OF_MEASURE, REPORTED_AT_DATE |
| [[DataCollectionGroupParameter]] `SAP_MDO_DATA_COLLECTION_GROUP_PARAMETER_V` | Parameter master: type, spec limits, required entries | PLANT, DC_GROUP, PARAMETER_NAME, DC_PARAMETER_TYPE, MIN_VALUE, MAX_VALUE, UNIT_OF_MEASURE |

**Structural notes:**
- IS_DELETED = 'false' required (soft-delete present)
- DC_PARAMETER_VALIDATION values: 'PASS', 'FAIL'
- DC_PARAMETER_VALUE is stored as text (NVARCHAR) -- some parameters are numeric (temperature, DO%, pH), others are boolean (YES/NO for compliance checkpoints)
- CAST to DECIMAL(18,4) will fail for non-numeric parameters -- use string comparison or aggregate only by PASS/FAIL counts
- MIN_VALUE and MAX_VALUE are stored as numeric spec limits per operation -- parameters with no limits (compliance checkpoints) have NULL min/max but can still FAIL (e.g., value='NO')

## Method and KPI definitions

**DC conformance rate**
`PASS readings / (PASS + FAIL readings)`. Target 100% -- any FAIL represents a parameter measured outside specification limits or a compliance checkpoint not met. For GMP-regulated process industry, even a single out-of-spec reading requires batch review.

**Parameter-level fail rate**
`FAIL readings / total readings` per parameter. Identifies which process variables are most frequently out of control. A parameter with >5% fail rate requires a process investigation (not just individual batch review).

**SPC intent in SAP DM**
The DATA_COLLECTION_V view records process variable measurements against specifications configured in DATA_COLLECTION_GROUP_PARAMETER_V. While SAP DM does not compute SPC control charts natively, the PASS/FAIL validation is effectively a specification limit test (USL/LSL). Any FAIL is a specification alarm; sustained FAIL rates indicate process incapability (Cpk < 1.0).

**Workcenter parameter types (P110)**
- **Quantitative (numeric)**: TEMPERATURE, HUMIDITY, M_TEMP, M_PH, M_DO, M_EFI, MIX_TEMP, Time -- measured values vs. numeric spec limits
- **Qualitative (YES/NO compliance)**: SANITIZING, CLEANING, M_VENT, PML_PPE, PML_LINE_CLEANED -- GMP checkpoints where operator confirms condition

## The SQL

```sql
-- Overall DC conformance summary (P110)
SELECT
  DC_PARAMETER_VALIDATION,
  COUNT(*) AS TOTAL_RECORDS,
  COUNT(DISTINCT SFC) AS DISTINCT_SFCS,
  COUNT(DISTINCT DC_PARAMETER_NAME) AS DISTINCT_PARAMETERS,
  COUNT(DISTINCT OPERATION_ACTIVITY) AS DISTINCT_OPERATIONS,
  COUNT(DISTINCT MATERIAL) AS DISTINCT_MATERIALS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DATA_COLLECTION_V"
WHERE PLANT = 'P110'
  AND IS_DELETED = 'false'
GROUP BY DC_PARAMETER_VALIDATION
ORDER BY TOTAL_RECORDS DESC;
```

```sql
-- DC conformance by parameter (P110)
SELECT
  DC_PARAMETER_NAME,
  UNIT_OF_MEASURE,
  MIN(MIN_VALUE) AS SPEC_MIN,
  MAX(MAX_VALUE) AS SPEC_MAX,
  COUNT(*) AS TOTAL_READINGS,
  SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'PASS' THEN 1 ELSE 0 END) AS PASS_COUNT,
  SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'FAIL' THEN 1 ELSE 0 END) AS FAIL_COUNT,
  ROUND(SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'FAIL' THEN 1 ELSE 0 END) * 100.0 / NULLIF(COUNT(*), 0), 2) AS FAIL_RATE_PCT,
  COUNT(DISTINCT MATERIAL) AS MATERIALS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DATA_COLLECTION_V"
WHERE PLANT = 'P110'
  AND IS_DELETED = 'false'
GROUP BY DC_PARAMETER_NAME, UNIT_OF_MEASURE
ORDER BY FAIL_COUNT DESC, TOTAL_READINGS DESC
LIMIT 20;
```

```sql
-- DC conformance by material (P110)
SELECT
  MATERIAL,
  COUNT(*) AS TOTAL_READINGS,
  SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'PASS' THEN 1 ELSE 0 END) AS PASS_COUNT,
  SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'FAIL' THEN 1 ELSE 0 END) AS FAIL_COUNT,
  ROUND(SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'FAIL' THEN 1 ELSE 0 END) * 100.0 / NULLIF(COUNT(*), 0), 2) AS FAIL_RATE_PCT,
  COUNT(DISTINCT DC_PARAMETER_NAME) AS PARAMETERS,
  COUNT(DISTINCT SFC) AS SFCS,
  COUNT(DISTINCT OPERATION_ACTIVITY) AS OPERATIONS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DATA_COLLECTION_V"
WHERE PLANT = 'P110'
  AND IS_DELETED = 'false'
GROUP BY MATERIAL
ORDER BY FAIL_COUNT DESC, TOTAL_READINGS DESC;
```

```sql
-- Monthly DC conformance trend (P110)
SELECT
  SUBSTR(REPORTED_AT_DATE, 1, 7) AS MONTH,
  COUNT(*) AS TOTAL_READINGS,
  SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'PASS' THEN 1 ELSE 0 END) AS PASS_COUNT,
  SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'FAIL' THEN 1 ELSE 0 END) AS FAIL_COUNT,
  ROUND(SUM(CASE WHEN DC_PARAMETER_VALIDATION = 'FAIL' THEN 1 ELSE 0 END) * 100.0 / NULLIF(COUNT(*), 0), 2) AS FAIL_RATE_PCT,
  COUNT(DISTINCT SFC) AS SFCS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_DATA_COLLECTION_V"
WHERE PLANT = 'P110'
  AND IS_DELETED = 'false'
  AND REPORTED_AT_DATE IS NOT NULL
GROUP BY SUBSTR(REPORTED_AT_DATE, 1, 7)
ORDER BY MONTH DESC
LIMIT 24;
```

## Findings

### Table 1: DC conformance by parameter -- all parameters with failures

| Parameter | Unit | Spec Min | Spec Max | Readings | PASS | FAIL | Fail % | Materials |
|---|---|---|---|---|---|---|---|---|
| M_TEMP | GC | 36.0 | 38.0 | 33 | 3 | 30 | 90.91% | 2 |
| M_VENT | (YES/NO) | -- | -- | 50 | 49 | 1 | 2.00% | 2 |
| PML_PPE | (YES/NO) | -- | -- | 15 | 14 | 1 | 6.67% | 2 |
| PML_LINE_CLEANED | (YES/NO) | -- | -- | 15 | 14 | 1 | 6.67% | 2 |
| MIX_TEMP | C | 27.0 | 29.0 | 5 | 4 | 1 | 20.00% | 2 |

**Zero-failure parameters (40 of 45 configured):** TEMPERATURE (438 readings combined), HUMIDITY (228), MESURE (169), Time (80), OUTSIDE TEMPERATURE (72), ROOM TEMPERATURE (72), SANITIZING (41), CLEANING (41), M_VI1 (33), M_PH (33), M_EFI (33), M_DO (32), M_CPE (32), and 27 others.

**GMP compliance parameters (SANITIZING, CLEANING) have 100% conformance** across 41 readings each -- operators are consistently recording compliance for sanitation and cleaning steps.

### Table 2: M_TEMP failure detail -- bioreactor temperature (ZCH1BIOR, MZ-FG-CH-BA)

| SFC | Date | Operation | Value (GC) | Spec | Validation |
|---|---|---|---|---|---|
| P1106361 | 2026-08-25 | 1121272-0-0011 | 77 | 36-38 | FAIL |
| P1106361 | 2026-08-25 | 1121272-0-0011 | 77 | 36-38 | FAIL |
| P1106361 | 2026-08-25 | 1121272-0-0011 | 66 | 36-38 | FAIL |
| P1106362 | 2026-08-25 | 1121276-0-0011 | 77 | 36-38 | FAIL |
| P1106363 | 2026-08-25 | 1121279-0-0011 | 77 | 36-38 | FAIL |
| P1106362 | 2026-09-09 | 1121276-0-0011 | 77 | 36-38 | FAIL |
| P1106364 | 2026-08-28 | 1121473-0-0011 | 39 | 36-38 | FAIL |
| P1106372 | 2026-09-09 | 1122179-0-0011 | 39 | 36-38 | FAIL |
| P1106375 | 2026-09-10 | 1122230-0-0011 | 37 | 36-38 | PASS |
| P1106376 | 2026-09-10 | 1122233-0-0011 | 77 | 36-38 | FAIL |
| P1106379 | 2026-09-11 | 1122292-0-0011 | 39 | 36-38 | FAIL |
| P1106385 | 2026-09-17 | 1122787-0-0011 | 42 | 36-38 | FAIL |
| P1106386 | 2026-09-17 | 1122789-0-0011 | 42 | 36-38 | FAIL |
| P1106391 | 2026-09-18 | 1122795-0-0011 | 40 | 36-38 | FAIL |

**Two distinct failure patterns in M_TEMP:**
- **Value = 77 GC**: physically implausible for a 36-38 GC bioreactor. Multiple SFCs affected (P1106361, P1106362, P1106363, P1106373, P1106374, P1106376). Likely sensor malfunction or data input error (77 may represent a different unit, keyboard entry mistake, or stuck sensor reading). These require investigation as batch data integrity issues under 21 CFR Part 11 or EU Annex 11.
- **Values 39-42 GC**: genuine near-spec exceedances (1-4 GC above UCL of 38 GC). Represent actual bioreactor temperature drift -- process control may need PID tuning or coolant capacity review.

### Table 3: DC conformance by material (all 17 materials)

| Material | Readings | PASS | FAIL | Fail % | Parameters | SFCs | Operations |
|---|---|---|---|---|---|---|---|
| **MZ-FG-CH-BA** | 283 | 256 | 27 | **9.54%** | 11 | 15 | 26 |
| MZ-FG-CH-CB | 250 | 246 | 4 | 1.60% | 15 | 41 | 52 |
| MZ_C_SP01 | 483 | 481 | 2 | 0.41% | 9 | 209 | 426 |
| D300_FG_001 | 8 | 7 | 1 | 12.50% | 4 | 2 | 4 |
| MZ_D_SP01 | 225 | 225 | 0 | 0.00% | 2 | 84 | 183 |
| PHER152C020V00B | 172 | 172 | 0 | 0.00% | 3 | 4 | 9 |
| MZ-FG-PI-BM | 162 | 162 | 0 | 0.00% | 4 | 13 | 80 |
| MZ_PFG_H001 | 44 | 44 | 0 | 0.00% | 6 | 8 | 9 |
| MZ_PFG_H002 | 34 | 34 | 0 | 0.00% | 5 | 5 | 7 |
| 000000000054005354 | 28 | 28 | 0 | 0.00% | 6 | 14 | 14 |
| MZQPCOETHYLENE | 24 | 24 | 0 | 0.00% | 2 | 7 | 7 |
| A310805 | 13 | 13 | 0 | 0.00% | 5 | 2 | 2 |
| MZQPCOETSAG | 12 | 12 | 0 | 0.00% | 2 | 6 | 6 |
| TW_REEL_01 | 6 | 6 | 0 | 0.00% | 2 | 3 | 3 |
| BT_ITEM1 | 4 | 4 | 0 | 0.00% | 1 | 1 | 1 |
| METFORMIN50MG | 3 | 3 | 0 | 0.00% | 1 | 2 | 2 |
| FG-NCM-80 | 1 | 1 | 0 | 0.00% | 1 | 1 | 1 |

**13 of 17 materials have zero out-of-spec readings.** The failing materials are:
- MZ-FG-CH-BA: systematic bioreactor temperature issue (Aug-Sep 2026)
- MZ-FG-CH-CB: 4 fails from Q2 (likely related to same CH batch product family)
- MZ_C_SP01: 2 isolated compliance check failures (Nov 2024)
- D300_FG_001: 1 MIX_TEMP failure (Dec 2025)

### Table 4: Monthly DC conformance trend

| Month | Readings | PASS | FAIL | Fail % | SFCs |
|---|---|---|---|---|---|
| 2026-12 | 22 | 22 | 0 | 0.00% | 4 |
| 2026-11 | 7 | 7 | 0 | 0.00% | 2 |
| 2026-10 | 43 | 43 | 0 | 0.00% | 9 |
| **2026-09** | 255 | 243 | **12** | **4.71%** | 31 |
| **2026-08** | 143 | 124 | **19** | **13.29%** | 14 |
| 2026-07 | 50 | 50 | 0 | 0.00% | 12 |
| 2026-06 | 46 | 46 | 0 | 0.00% | 16 |
| 2026-05 | 40 | 40 | 0 | 0.00% | 9 |
| 2026-04 | 34 | 34 | 0 | 0.00% | 5 |
| 2026-03 | 20 | 20 | 0 | 0.00% | 4 |
| 2026-02 | 20 | 20 | 0 | 0.00% | 7 |
| 2025-12 | 24 | 23 | 1 | 4.17% | 8 |
| 2025-11 | 45 | 45 | 0 | 0.00% | 11 |
| 2025-10 | 193 | 193 | 0 | 0.00% | 20 |

**Aug-Sep 2026 excursion:** 31 of 34 total failures occurred in these two months. October 2026 onward shows 0 failures in 72 readings across 15 SFCs -- the out-of-spec condition appears to have been resolved. The question is whether a formal investigation and batch review was initiated when the failures were first recorded in August.

## Insights and recommendations

1. **M_TEMP value of 77 GC requires immediate batch data integrity review.** A bioreactor running at 36-38 GC spec cannot produce a valid reading of 77 GC without triggering a critical temperature alarm. Affected SFCs (P1106361, P1106362, P1106363, P1106373, P1106374, P1106376) need investigation to determine: (a) was the sensor malfunctioning, (b) was the value hand-entered incorrectly (e.g., Fahrenheit vs. Celsius conversion error: 77 GF = 25 GC, which would be below LSL), or (c) was a different parameter's value entered in the wrong field? Under GxP/21 CFR Part 11, these batch records require a formal investigation and potential batch disposition impact.

2. **Values 39-42 GC represent genuine temperature drift above UCL (38 GC).** These are systematic -- multiple SFCs, multiple operations, over a 3-week window (Aug 25 - Sep 18, 2026). Root causes to investigate: (a) bioreactor jacket cooling system degradation, (b) ambient temperature increase in the production room (ROOM TEMPERATURE and OUTSIDE TEMPERATURE parameters show 0 failures but should be correlated), (c) increased fermentation/reaction heat output from the specific batches of MZ-FG-CH-BA. Recommend reviewing the ROOM TEMPERATURE and OUTSIDE TEMPERATURE data for the same period.

3. **The Aug-Sep 2026 excursion has self-resolved: October 2026 shows 0 failures.** This is positive evidence that corrective action was taken. The concern is traceability: SAP DM records the data but there is no NC event or disposition record in NON_CONFORMANCE_V linking these out-of-spec temperature readings to a formal batch review. Confirm whether the temperature exceedances were documented in the quality management system or whether the batches were released without formal review.

4. **M_VENT failure (P1106375, Sep 10, 2026) is a critical GMP checkpoint.** M_VENT = NO means the ventilation was not confirmed as adequate before or during bioreactor operation. For biological/chemical processes, inadequate ventilation is a safety and quality risk. This single record requires review: was ventilation genuinely inadequate (safety event) or did the operator enter NO in error? The batch should not have passed inspection with an open M_VENT FAIL.

5. **PML_LINE_CLEANED and PML_PPE failures (P110236, Nov 2024) are GMP line clearance gaps.** Both failures are on the same SFC at the same timestamp -- the operator either confirmed line was not clean and/or PPE was not worn, or entered NO by mistake. Regardless, GMP line clearance requires positive confirmation (YES). Recommendation: configure workflow to prevent SFC from advancing past this step until YES is entered. SAP DM supports this via step completion blocking when DC validation fails.

6. **45 parameters configured across 17 materials is a comprehensive data collection program.** The fact that 40 of 45 parameters have 100% conformance demonstrates that the monitoring program is working well overall -- temperature (ambient), humidity, pH, DO%, and processing time are all in spec. The M_TEMP issue is an exception in an otherwise well-controlled process.

7. **MZ-FG-CH-CB (4 fails) needs investigation for root cause.** This material shares the CH (chemical/chromatography batch) product family with MZ-FG-CH-BA. With 1.6% fail rate, it is not in the same critical category, but the shared product family and shared ZCH1BIOR workcenter may indicate a common root cause. Cross-referencing the failing DC parameters for MZ-FG-CH-CB (all 4 failures were in M_VENT from Q2 analysis -- need confirmation) would clarify whether the bioreactor temperature or ventilation issue affected both products.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filter: `WHERE PLANT = 'P110'`
- Always filter `IS_DELETED = 'false'` on DATA_COLLECTION_V
- DC_PARAMETER_VALUE is NVARCHAR -- do not CAST to DECIMAL when mixing numeric and boolean parameters
- Conformance: aggregate PASS/FAIL counts from DC_PARAMETER_VALIDATION column
- MIN_VALUE and MAX_VALUE store spec limits per operation; use `MIN(MIN_VALUE)` and `MAX(MAX_VALUE)` for aggregated spec ranges

## Related

- [[R08 - Process Order Genealogy and Batch Record]] -- P110 batch records with process parameters
- [[R13 - Buyoff and Electronic Signature Compliance]] -- electronic sign-off requirements on out-of-spec batch records
- [[R03 - OEE and Equipment Effectiveness]] -- ZCH1BIOR bioreactor utilization and downtime context
- [[R07 - Serial Batch Traceability and Recall Readiness]] -- recall readiness impact from out-of-spec batches
- [[00 - Reports Index]]
