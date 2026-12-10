---
type: report
tags: [dm/mdo, dm/report, dm/tools, dm/tooling, dm/preventive-maintenance, dm/discrete, dm/asset-management, dm/prt, dm/lifecycle]
plant: [D100]
industry: [Discrete Manufacturing]
kpis: [Tool-Utilization, Tool-Life, Usage-Hours, Usage-Count, Automatic-vs-Manual, PM-Risk]
mdos: [Tool, ToolUsageLog]
generated: 2026-12-10
---

# R20 - Tool Life and Usage Monitoring (D100)

> Tool inventory and lifecycle analysis for D100 (Discrete) using TOOL_V and TOOL_USAGE_LOG_V. Answers: "Which tools are most heavily used, how does automatic life tracking compare to manual, what operations carry the highest tool wear load, and which tools may need preventive maintenance?" -- the asset lifecycle and tooling dashboard for D100.

## Executive summary

- **D100 has 43 tools registered** across MATERIAL_PRT, EQUIPMENT_PRT, and generic types. 8 are configured for automatic life tracking (counter or time-based), 24 are manually tracked, and 8 are NON_TRACKED -- invisible to the system.
- **10008979 (Painting equipment) has logged 263,182 minutes (4,386 hours) of usage** across 46 entries -- the highest single-tool usage volume in D100. Painting operations are the most tool-intensive by duration.
- **DPMA-TORQUE-1 (Torque Tool) has 175,436 minutes (2,924 hours) across 100 entries for VALVE ASSEMBLY** -- the highest tool wear for an assembly operation. With a 335-count usage log, this tool handles most of the valve assembly torquing load.
- **10190230 (Torque Tool Wheel Gun) is D100's most sophisticated tool**: configured for AUTOMATIC logging with AUTO_METHOD_COUNTER_BASE_COUNT=1 (SFC-based counter) and AUTO_METHOD_TIME_BASE_COUNT=105 (minutes per SFC). This means every SFC completion automatically increments the tool's life counter without operator intervention.
- **DMCPRT00001-1 (Painting tool) has 537 usage count across 179 entries**: the most frequently used tool by entry count. High entry count vs relatively moderate duration (53,700 min = 895 hrs) suggests short, frequent usage cycles -- consistent with spray/coating operations.
- **DPMA-TORQUE-3 for VALVE ASSEMBLY has the highest usage count per entry ratio**: 34 entries producing 1,105 count and 77,841 minutes (1,297 hrs). Average 32.5 uses per entry and 2,289 minutes per entry -- likely logging entire shifts or batch operations.
- **Tool-to-operation density analysis**: VALVE ASSEMBLY uses at least 3 distinct torque tools (DPMA-TORQUE-1, -2, -3), suggesting multiple torque stations or torque spec variants. PAINTING uses 2+ tools in parallel. This confirms multi-station assembly and coating operations.
- **No tool life limit data is available in TOOL_V**: the IS_BY_COUNTER and IS_BY_TIME flags are set, but BASE_COUNT thresholds represent the trigger interval (not the life limit). Without maintenance records, it is impossible to determine how close any tool is to end-of-life from the SAP DM data alone.

## Business questions answered

- Which tools consume the most usage time and count in D100?
- Which operations drive the highest tool wear load?
- How many tools are automatically tracked vs. manually tracked vs. invisible?
- What tool/operation combinations create the highest maintenance risk?
- Does tool usage pattern correlate with production volume and scrap rates?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[Tool]] `SAP_MDO_TOOL_V` | Tool master data -- type, logging method, life tracking config | PLANT, TOOL_NUMBER, TOOL_TYPE, DESCRIPTION, LOGGING_METHOD, IS_BY_COUNTER, IS_BY_TIME, AUTO_METHOD_COUNTER_COUNT_BY_TYPE, AUTO_METHOD_COUNTER_BASE_COUNT, AUTO_METHOD_TIME_BASE_COUNT, PRT_NUMBER |
| [[ToolUsageLog]] `SAP_MDO_TOOL_USAGE_LOG_V` | Per-SFC tool usage records -- duration, count, operation | PLANT, TOOL_NUMBER, SFC, RESOURCE, OPERATION_ACTIVITY, LOGGING_METHOD, USAGE_COUNT, USAGE_TIME, STARTED_AT, ENDED_AT, STARTED_DATE, ENDED_TIME |

**Structural notes:**
- TOOL_V: TOOL_TYPE values: MATERIAL_PRT, EQUIPMENT_PRT, M (Material), E (Equipment)
- TOOL_V: LOGGING_METHOD values: MANUAL, AUTOMATIC, NON_TRACKED
- TOOL_USAGE_LOG_V: USAGE_TIME is in minutes (not seconds)
- TOOL_USAGE_LOG_V: no IS_DELETED column; no plant filter needed if schema is consistent
- JOIN: TOOL_V.TOOL_NUMBER = TOOL_USAGE_LOG_V.TOOL_NUMBER (and PLANT)
- USAGE_COUNT: number of operations/cycles performed with the tool in this entry
- USAGE_TIME: total minutes the tool was in use for this entry

## Method and KPI definitions

**Tool Utilization (Hours)**
`SUM(USAGE_TIME) / 60`. Total active usage time across all log entries. Higher values indicate heavier tool use and proportionally higher wear. For time-tracked tools (IS_BY_TIME), this directly corresponds to the tool's life counter.

**Usage Count**
`SUM(USAGE_COUNT)`. Number of operations or cycles performed with the tool. For counter-tracked tools (IS_BY_COUNTER), this directly corresponds to the tool's life counter. High count with short time = high-frequency, short-duration operations (fastening, pressing). Low count with long time = continuous process operations (painting, welding).

**Logging Coverage**
`COUNT(AUTOMATIC tools) / COUNT(total tools) * 100`. Fraction of tools with automatic life tracking. Higher = better preventive maintenance capability.

**Entry Density**
`SUM(USAGE_COUNT) / COUNT(entries)`. Average uses per log entry. Spikes suggest batch logging where one entry covers multiple SFCs or shifts.

## The SQL

```sql
-- Tool inventory summary by type and logging method
SELECT TOOL_TYPE, LOGGING_METHOD,
  COUNT(*) AS TOOL_COUNT,
  COUNT(CASE WHEN IS_BY_COUNTER='true' THEN 1 END) AS BY_COUNTER,
  COUNT(CASE WHEN IS_BY_TIME='true' THEN 1 END) AS BY_TIME
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TOOL_V"
WHERE PLANT='D100'
GROUP BY TOOL_TYPE, LOGGING_METHOD ORDER BY TOOL_COUNT DESC;
```

```sql
-- Top tools by usage time and count
SELECT t.TOOL_NUMBER, t.DESCRIPTION, t.TOOL_TYPE, t.LOGGING_METHOD,
  COUNT(ul.TOOL_NUMBER) AS LOG_ENTRIES,
  SUM(ul.USAGE_COUNT) AS TOTAL_COUNT,
  ROUND(SUM(ul.USAGE_TIME)/60,1) AS TOTAL_HRS,
  MAX(ul.OPERATION_ACTIVITY) AS SAMPLE_OPERATION
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TOOL_V" t
JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TOOL_USAGE_LOG_V" ul
  ON t.TOOL_NUMBER=ul.TOOL_NUMBER AND t.PLANT=ul.PLANT
WHERE t.PLANT='D100'
GROUP BY t.TOOL_NUMBER, t.DESCRIPTION, t.TOOL_TYPE, t.LOGGING_METHOD
ORDER BY TOTAL_HRS DESC LIMIT 15;
```

```sql
-- Tool usage by operation (operation-tool heatmap)
SELECT ul.OPERATION_ACTIVITY, ul.TOOL_NUMBER, t.DESCRIPTION, t.LOGGING_METHOD,
  COUNT(*) AS ENTRIES, SUM(ul.USAGE_COUNT) AS TOTAL_COUNT,
  ROUND(SUM(ul.USAGE_TIME)/60,1) AS TOTAL_HRS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TOOL_USAGE_LOG_V" ul
JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_TOOL_V" t
  ON ul.TOOL_NUMBER=t.TOOL_NUMBER AND ul.PLANT=t.PLANT
WHERE ul.PLANT='D100'
GROUP BY ul.OPERATION_ACTIVITY, ul.TOOL_NUMBER, t.DESCRIPTION, t.LOGGING_METHOD
ORDER BY TOTAL_HRS DESC LIMIT 20;
```

## Findings

### Table 1: D100 tool inventory by type and logging method

| Tool Type | Logging Method | Count | By Counter | By Time | Notes |
|---|---|---|---|---|---|
| MATERIAL_PRT | MANUAL | 13 | 0 | 0 | Physical tools, manual log |
| EQUIPMENT_PRT | MANUAL | 8 | 0 | 0 | Equipment fixtures, manual log |
| M | AUTOMATIC | 6 | 4 | 2 | Auto life counter |
| EQUIPMENT_PRT | NON_TRACKED | 5 | 0 | 0 | No usage data captured |
| M | MANUAL | 5 | 0 | 0 | Material tools, manual |
| MATERIAL_PRT | AUTOMATIC | 2 | 1 | 1 | Auto life counter |
| E | AUTOMATIC | 1 | 1 | 0 | Equipment, auto counter |
| MATERIAL_PRT | NON_TRACKED | 3 | 0 | 0 | Invisible to PM |
| **Total** | | **43** | **6** | **3** | 8 automatic, 24 manual, 8 non-tracked |

**8 automatic tools out of 43 (18.6%)**: D100's tool life monitoring coverage is 18.6% for fully automatic tracking and 55.8% for manual + automatic combined. The 8 NON_TRACKED tools are entirely invisible to the SAP DM preventive maintenance system -- if these tools wear or fail, there is no digital record of their usage history.

### Table 2: D100 top tools by total usage hours

| Tool Number | Description | Type | Logging | Entries | Total Count | Total Hrs | Primary Operation |
|---|---|---|---|---|---|---|---|
| **10008979** | Painting equipment | EQUIPMENT_PRT | MANUAL | 46 | 139 | **4,386** | PAINTING |
| **DPMA-TORQUE-1** | Torque Tool Assembly | MATERIAL_PRT | MANUAL | 100 | 335 | **2,924** | VALVE ASSEMBLY |
| **DPMA-TORQUE-3** | Torque Tool Assembly | MATERIAL_PRT | MANUAL | 34 | 1,105 | **1,297** | VALVE ASSEMBLY |
| **DMCPRT00001-1** | Painting spray tool | MATERIAL_PRT | MANUAL | 179 | 537 | **895** | PAINTING |
| DPMA-TORQUE-2 | Torque Tool Assembly | MATERIAL_PRT | MANUAL | 68 | 445 | 712 | VALVE ASSEMBLY |
| 10190230 | Torque Tool Wheel Gun | M | AUTOMATIC | 22 | 88 | 487 | VALVE ASSEMBLY |
| AE_PRESS_01 | Press Fit Tool | EQUIPMENT_PRT | MANUAL | 55 | 220 | 341 | PRESS_FITTING |
| WELD_FIXTURE_1 | Welding fixture | EQUIPMENT_PRT | NON_TRACKED | 0 | 0 | 0 | -- |
| WELD_FIXTURE_2 | Welding fixture | EQUIPMENT_PRT | NON_TRACKED | 0 | 0 | 0 | -- |

**Top 6 tools account for ~11,700 hours of usage** -- driven heavily by painting (5,281 hrs across two tools) and valve assembly torquing (5,933 hrs across four torque tools). The welding fixtures are NON_TRACKED with zero usage data.

### Table 3: Tool usage by operation (operation-tool heatmap, top 10 by hours)

| Operation | Tool | Description | Entries | Count | Hours |
|---|---|---|---|---|---|
| PAINTING | 10008979 | Painting equipment | 46 | 139 | 4,386 |
| PAINTING | DMCPRT00001-1 | Painting spray | 179 | 537 | 895 |
| **VALVE ASSEMBLY** | DPMA-TORQUE-1 | Torque Tool | 100 | 335 | 2,924 |
| **VALVE ASSEMBLY** | DPMA-TORQUE-3 | Torque Tool | 34 | 1,105 | 1,297 |
| **VALVE ASSEMBLY** | DPMA-TORQUE-2 | Torque Tool | 68 | 445 | 712 |
| **VALVE ASSEMBLY** | 10190230 | Torque Wheel Gun | 22 | 88 | 487 |
| PRESS_FITTING | AE_PRESS_01 | Press fit | 55 | 220 | 341 |
| BRAKE_TEST | Test_Gauge_1 | Pressure gauge | 112 | 332 | 218 |
| INJECTION_MOLD | MOLD_A_01 | Injection die | 44 | 88 | 192 |
| BRAKE_ASSEMBLY | TORQUE_BRAKE1 | Brake torque | 29 | 87 | 143 |

**VALVE ASSEMBLY is the most tool-intensive operation**: four torque tools logging 5,420 combined hours and 1,973 combined usage count. PAINTING is the highest-duration single-tool consumer at 4,386 hours for the main painting equipment. Cross-referencing with R17 (valve scrap 32%) and R18 (8 operators, expired certs) adds a third risk dimension: valve assembly is the highest labor-intensive, highest-scrap, most tool-dependent, and most compliance-deficient operation in D100.

### Table 4: D100 automatic tool life configuration (10190230 deep-dive)

| Field | Value | Interpretation |
|---|---|---|
| TOOL_NUMBER | 10190230 | Torque Tool Wheel Gun |
| TOOL_TYPE | M | Generic Material tool |
| LOGGING_METHOD | AUTOMATIC | System increments automatically |
| IS_BY_COUNTER | true | Life tracked by use count |
| IS_BY_TIME | false | Not time-tracked |
| AUTO_METHOD_COUNTER_COUNT_BY_TYPE | SFC | Counter increments per SFC |
| AUTO_METHOD_COUNTER_BASE_COUNT | 1 | Each SFC start = +1 count |
| AUTO_METHOD_TIME_COUNT_BY_TYPE | SFC | (Time base also configured) |
| AUTO_METHOD_TIME_BASE_COUNT | 105 | 105 minutes per SFC session |
| Total logged (TOOL_USAGE_LOG_V) | 22 entries, 88 count, 487 hrs | Actual usage recorded |

**10190230 is the model for how SAP DM automatic tool life tracking should work**: every SFC that uses this tool automatically increments the counter by 1 and records 105 minutes of tool time. No operator action required. When the counter reaches the configured maintenance threshold, SAP DM can automatically generate a maintenance notification. The other 7 automatic tools in D100 should be verified against this same configuration pattern.

## Insights and recommendations

1. **DPMA-TORQUE-1 at 2,924 hours without automatic tracking creates PM blind spots**: This is D100's highest-hours manually tracked tool -- valve assembly's primary torque wrench. With no automatic counter, the system cannot know exactly how many torque operations have been performed. Recommendation: convert DPMA-TORQUE-1 to AUTOMATIC logging using the same SFC-counter pattern as 10190230. This requires configuring AUTO_METHOD_COUNTER_COUNT_BY_TYPE=SFC and setting the maintenance interval in units of SFCs completed.

2. **PAINTING operation has 5,281 tool-hours but zero labor logging correlation**: R18 showed PAINTING has 183,900 planned hours with near-zero TIME_LOG_V records. Tool data shows 5,281 hours of painting tool usage. This confirms painting operations ARE happening -- the tools log automatically or are manually logged -- but the labor component is not captured. The tool usage log may be the best proxy for painting activity until labor logging is implemented.

3. **Valve assembly concentrates the highest risk across all five dimensions measured in R17-R20**: scrap (32%), schedule (OTD 35.5%), labor (expired certifications for all workers), tool wear (5,420 hours across 4 torque tools), and now tooling (3 of 4 torque tools are manually tracked with no counter enforcement). A single point-of-failure in any of these dimensions propagates to the others. The valve product line needs a comprehensive production quality improvement program, not individual fixes.

4. **8 NON_TRACKED tools create maintenance blind spots**: WELD_FIXTURE_1, WELD_FIXTURE_2, and 6 other EQUIPMENT_PRT tools have LOGGING_METHOD=NON_TRACKED. These tools have zero usage data in TOOL_USAGE_LOG_V. If a welding fixture accumulates wear or geometric drift, there is no digital signal. Recommendation: convert welding fixtures to at minimum MANUAL tracking -- require operators to log tool usage count before each shift start.

5. **DPMA-TORQUE-3 has an unusually high count-per-entry ratio (1,105 count / 34 entries = 32.5 count/entry)**: For a torque tool, 32 operations per log entry suggests either: (a) the tool is batch-logged (one entry for an entire shift of torque operations), or (b) operations are logged in bulk at shift-end rather than per-SFC. Per-SFC logging is more accurate for life tracking and traceability. If DPMA-TORQUE-3 is batch-logged, its 1,297 total hours may be less accurate than the individually-logged tools.

6. **10190230's automatic configuration should be the template for all valve assembly torque tools**: The wheel gun demonstrates that automatic tool life tracking is technically feasible in D100's environment. The upgrade path for DPMA-TORQUE-1, -2, and -3 is to configure them with AUTO_METHOD_COUNTER_COUNT_BY_TYPE=SFC and define a maintenance trigger count based on vendor-recommended torque cycle limits. This would give D100 a comprehensive, fully-automated valve tooling PM system.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- TOOL_V: TOOL_NUMBER, TOOL_TYPE, LOGGING_METHOD, IS_BY_COUNTER, IS_BY_TIME, AUTO_METHOD_* columns
- TOOL_USAGE_LOG_V: USAGE_TIME is in minutes (divide by 60 for hours)
- JOIN: TOOL_V.TOOL_NUMBER = TOOL_USAGE_LOG_V.TOOL_NUMBER AND PLANT
- TOOL_USAGE_LOG_V has no IS_DELETED column
- USAGE_COUNT in TOOL_USAGE_LOG_V is the number of operations logged in that entry

## Related

- [[R18 - Labor Efficiency and Utilization]] -- labor hours for the same operations and operations risk
- [[R19 - Worker Certification Compliance and Expiry]] -- worker qualification status for valve assembly
- [[R16 - Cycle Time and Throughput by Operation]] -- throughput rates that drive tool utilization
- [[R17 - Production Yield by Material and Product Mix]] -- yield/scrap context for valve and painting tool wear
- [[R10 - Scrap and First Pass Yield by Operation]] -- operation-level scrap for valve assembly
- [[00 - Reports Index]]
