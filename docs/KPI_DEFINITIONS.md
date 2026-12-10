# KPI Definitions Reference

All KPIs used across the 20 reports, with formulas, MDO views, and worked examples.

---

## OEE: Overall Equipment Effectiveness

**Formula:**
```
OEE = Availability × Performance × Quality
```

**Components:**

| Component | Formula | Description |
|---|---|---|
| Availability | (Planned Time - Downtime) / Planned Time | Fraction of scheduled time the equipment was available |
| Performance | (Ideal Cycle Time × Actual Output) / Run Time | How fast equipment ran vs its rated speed |
| Quality | Good Units / Total Units Started | Fraction of units produced without defects |

**MDO Views:** `SAP_MDO_OEE_V`, `SAP_MDO_DOWNTIME_V`, `SAP_MDO_SFC_STEP_STATUS_V`

**World-class benchmark:** OEE > 85% is considered world-class. Most plants run 40-60%.

**Example calculation:**
```sql
-- OEE components per workcenter
SELECT RESOURCE,
  CAST(AVAILABLE_TIME AS DECIMAL(18,4)) AS AVAIL_MIN,
  CAST(DOWNTIME AS DECIMAL(18,4)) AS DOWN_MIN,
  CAST(TOTAL_OUTPUT AS DECIMAL(18,4)) AS OUTPUT,
  CAST(GOOD_OUTPUT AS DECIMAL(18,4)) AS GOOD,
  ROUND(
    ((CAST(AVAILABLE_TIME AS DECIMAL(18,4)) - CAST(DOWNTIME AS DECIMAL(18,4)))
     / NULLIF(CAST(AVAILABLE_TIME AS DECIMAL(18,4)), 0)) * 100,
    1) AS AVAILABILITY_PCT
FROM "<SCHEMA>"."SAP_MDO_OEE_V"
WHERE PLANT = 'D100';
```

**Reports using OEE:** R01, R02, R03, R04

---

## MTBF: Mean Time Between Failures

**Formula:**
```
MTBF = Total Uptime / Number of Failures
```

**MDO View:** `SAP_MDO_DOWNTIME_V`

**Notes:**
- "Failure" = unplanned downtime event (DOWNTIME_TYPE = 'BREAKDOWN' or similar)
- Planned maintenance events are not failures
- Higher MTBF = more reliable equipment

**Example calculation:**
```sql
SELECT RESOURCE,
  COUNT(*) AS FAILURE_COUNT,
  SUM(CAST(DURATION AS DECIMAL(18,4))) AS TOTAL_DOWNTIME_MIN,
  -- Total calendar time needs to come from your production schedule
  -- MTBF = (Total_Calendar_Minutes - Total_Downtime_Minutes) / Failure_Count
  ROUND(
    (8 * 60 * 365 - SUM(CAST(DURATION AS DECIMAL(18,4))))
    / NULLIF(COUNT(*), 0),
    1) AS MTBF_MINUTES
FROM "<SCHEMA>"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND DOWNTIME_TYPE = 'BREAKDOWN'
GROUP BY RESOURCE
ORDER BY MTBF_MINUTES ASC;
```

**Reports using MTBF:** R02, R03

---

## MTTR: Mean Time To Repair

**Formula:**
```
MTTR = Total Repair Time / Number of Failures
```

**MDO View:** `SAP_MDO_DOWNTIME_V`

**Notes:**
- Uses the same DOWNTIME_V data as MTBF
- Lower MTTR = faster repair capability
- Combine with MTBF to compute availability: `Availability = MTBF / (MTBF + MTTR)`

**Example calculation:**
```sql
SELECT RESOURCE,
  COUNT(*) AS FAILURE_COUNT,
  ROUND(SUM(CAST(DURATION AS DECIMAL(18,4))) / NULLIF(COUNT(*), 0), 1) AS MTTR_MINUTES,
  ROUND(SUM(CAST(DURATION AS DECIMAL(18,4))) / 60, 1) AS TOTAL_REPAIR_HRS
FROM "<SCHEMA>"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
GROUP BY RESOURCE
ORDER BY MTTR_MINUTES DESC;
```

**Reports using MTTR:** R02, R03

---

## FPY: First Pass Yield

**Formula:**
```
FPY = Good Units (no rework, no scrap) / Total Units Started
```

**MDO View:** `SAP_MDO_SFC_STEP_STATUS_V`

**Notes:**
- FPY measures whether a unit passes every operation on the **first attempt**
- A unit that required rework counts as a failure even if it ultimately passes
- Differs from overall yield (which includes reworked units)
- Computed per operation or for the full routing

**Example calculation:**
```sql
SELECT OPERATION_ACTIVITY,
  SUM(CAST(QUANTITY_IN_QUEUE AS DECIMAL(18,4))) AS UNITS_STARTED,
  SUM(CAST(QUANTITY_DONE AS DECIMAL(18,4))) AS UNITS_DONE,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS UNITS_SCRAPPED,
  ROUND(
    SUM(CAST(QUANTITY_DONE AS DECIMAL(18,4)))
    / NULLIF(SUM(CAST(QUANTITY_IN_QUEUE AS DECIMAL(18,4))), 0) * 100,
    1) AS FPY_PCT
FROM "<SCHEMA>"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
GROUP BY OPERATION_ACTIVITY
ORDER BY FPY_PCT ASC;
```

**Key results from D100:**
- BRAKE_ASSEMBLY: FPY 61.5% (worst)
- VALVE ASSEMBLY: FPY 68%
- PRESS_FITTING: FPY 94.3% (best)
- D100 weighted average: 78.2%

**Reports using FPY:** R10

---

## OTD: On-Time Delivery

**Formula:**
```
OTD = Orders completed on or before planned completion date / Total completed orders × 100
```

**MDO Views:** `SAP_MDO_ORDER_SCHEDULE_V`, `SAP_MDO_ORDER_V`

**Notes:**
- Uses `PLANNED_COMP_DATE` from ORDER_SCHEDULE_V as the target
- Uses `ACTUAL_COMP_DATE` or `CLOSE_DATE` from ORDER_V as actual
- Late = actual completion date > planned completion date
- Missing planned dates = cannot be measured (count separately)

**Example calculation:**
```sql
SELECT o.OPERATION_ACTIVITY,
  COUNT(*) AS TOTAL_ORDERS,
  SUM(CASE WHEN o.ACTUAL_COMP_DATE <= s.PLANNED_COMP_DATE THEN 1 ELSE 0 END) AS ON_TIME,
  ROUND(
    SUM(CASE WHEN o.ACTUAL_COMP_DATE <= s.PLANNED_COMP_DATE THEN 1 ELSE 0 END) * 100.0
    / NULLIF(COUNT(*), 0),
    1) AS OTD_PCT
FROM "<SCHEMA>"."SAP_MDO_ORDER_V" o
JOIN "<SCHEMA>"."SAP_MDO_ORDER_SCHEDULE_V" s
  ON o.SHOP_ORDER = s.SHOP_ORDER AND o.PLANT = s.PLANT
WHERE o.PLANT = 'D100'
  AND s.IS_DELETED = 'false'
  AND o.STATUS = 'DONE'
GROUP BY o.OPERATION_ACTIVITY
ORDER BY OTD_PCT ASC;
```

**Key results from D100:**
- VALVE ASSEMBLY: OTD 35.5% (worst -- 2 of 3 orders late)
- BRAKE_TEST: OTD 72.1% (best)
- D100 weighted average: 48.2%

**Reports using OTD:** R15

---

## Labor Capture Rate

**Formula:**
```
Labor Capture Rate = SUM(Actual logged hours) / SUM(Planned hours) × 100
```

**MDO Views:** `SAP_MDO_TIME_LOG_V`, `SAP_MDO_ORDER_SCHEDULE_V`

**Notes:**
- TIME_LOG_V captures hours actually entered by workers in SAP DM
- ORDER_SCHEDULE_V contains the planned hours per order
- Low capture rate indicates workers are not logging time in the system (not that they are idle)
- Use TYPE='DIRECT_LABOR' and STATUS IN ('STOPPED','APPROVED') for completed labor entries
- Column is WORK_CENTER (not WORKCENTER)

**Example calculation:**
```sql
SELECT tl.WORK_CENTER,
  ROUND(SUM(CAST(tl.LOGGED_TIME AS DECIMAL(18,4))) / 60, 1) AS ACTUAL_HRS,
  SUM(CAST(s.PLANNED_DURATION AS DECIMAL(18,4))) AS PLANNED_HRS,
  ROUND(
    SUM(CAST(tl.LOGGED_TIME AS DECIMAL(18,4))) / 60
    / NULLIF(SUM(CAST(s.PLANNED_DURATION AS DECIMAL(18,4))), 0) * 100,
    1) AS CAPTURE_RATE_PCT
FROM "<SCHEMA>"."SAP_MDO_TIME_LOG_V" tl
JOIN "<SCHEMA>"."SAP_MDO_ORDER_SCHEDULE_V" s
  ON tl.SHOP_ORDER = s.SHOP_ORDER AND tl.PLANT = s.PLANT
WHERE tl.PLANT = 'D100'
  AND tl.IS_DELETED = 'false'
  AND tl.TYPE = 'DIRECT_LABOR'
  AND tl.STATUS IN ('STOPPED', 'APPROVED')
  AND s.IS_DELETED = 'false'
GROUP BY tl.WORK_CENTER
ORDER BY CAPTURE_RATE_PCT DESC;
```

**Key results from D100:**
- Overall: ~5% capture rate (most labor logged outside SAP DM)
- BRAKE_TEST: 16.9% (best, internal benchmark)
- AE_ASM1: 20.5%
- VALVE ASSEMBLY: 7.1%
- BEBASSEMBLY1 anomaly: 3,264 hrs from 1 entry (data quality issue)

**Reports using Labor Capture Rate:** R18

---

## Certification Compliance Rate

**Formula:**
```
Compliance Rate = Valid (non-expired) certifications / Total active certifications × 100
```

**MDO View:** `SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V`

**Notes:**
- STATUS_DESCRIPTION = 'CERTIFIED' means valid
- Compare EXPIRATION_TIMESTAMP to current date for expiry check
- IS_DELETED = 'false' filters deactivated assignments
- Does not include REVOKED accounts (test/system accounts)

**Example calculation:**
```sql
SELECT
  COUNT(*) AS TOTAL_ACTIVE,
  SUM(CASE WHEN STATUS_DESCRIPTION = 'CERTIFIED'
           AND (EXPIRATION_TIMESTAMP IS NULL
                OR EXPIRATION_TIMESTAMP > CURRENT_TIMESTAMP) THEN 1 ELSE 0 END) AS VALID,
  SUM(CASE WHEN EXPIRATION_TIMESTAMP < CURRENT_TIMESTAMP THEN 1 ELSE 0 END) AS EXPIRED,
  ROUND(
    SUM(CASE WHEN STATUS_DESCRIPTION = 'CERTIFIED'
             AND (EXPIRATION_TIMESTAMP IS NULL
                  OR EXPIRATION_TIMESTAMP > CURRENT_TIMESTAMP) THEN 1 ELSE 0 END) * 100.0
    / NULLIF(COUNT(*), 0),
    1) AS COMPLIANCE_RATE_PCT
FROM "<SCHEMA>"."SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND STATUS_DESCRIPTION != 'REVOKED';
```

**Key results:**
- D100 compliance: 66.7% (18 valid out of 27 active)
- Longest overdue: I563062 VALVE_ASSY expired 922 days ago
- Most urgent: I821728 VALVE_ASSY expires in 18 days (2026-12-28)

**Reports using Cert Compliance:** R19

---

## Tool Utilization (Hours)

**Formula:**
```
Tool Utilization (hrs) = SUM(USAGE_TIME) / 60
```

**MDO View:** `SAP_MDO_TOOL_USAGE_LOG_V`

**Notes:**
- USAGE_TIME is stored in **minutes** -- always divide by 60 for hours
- USAGE_COUNT = number of operations performed with the tool
- For counter-tracked tools: USAGE_COUNT drives the life counter
- For time-tracked tools: USAGE_TIME drives the life counter
- NON_TRACKED tools have zero entries in this view

**Example calculation:**
```sql
SELECT t.TOOL_NUMBER, t.DESCRIPTION, t.LOGGING_METHOD,
  COUNT(ul.TOOL_NUMBER) AS LOG_ENTRIES,
  SUM(ul.USAGE_COUNT) AS TOTAL_OPS,
  ROUND(SUM(ul.USAGE_TIME) / 60, 1) AS TOTAL_HRS,
  MAX(ul.OPERATION_ACTIVITY) AS PRIMARY_OPERATION
FROM "<SCHEMA>"."SAP_MDO_TOOL_V" t
JOIN "<SCHEMA>"."SAP_MDO_TOOL_USAGE_LOG_V" ul
  ON t.TOOL_NUMBER = ul.TOOL_NUMBER AND t.PLANT = ul.PLANT
WHERE t.PLANT = 'D100'
GROUP BY t.TOOL_NUMBER, t.DESCRIPTION, t.LOGGING_METHOD
ORDER BY TOTAL_HRS DESC;
```

**Key results from D100:**
- 10008979 (Painting equipment): 4,386 hrs
- DPMA-TORQUE-1 (Valve Assembly): 2,924 hrs
- 43 total tools; 8 automatic (18.6%), 24 manual, 8 NON_TRACKED (zero data)

**Reports using Tool Utilization:** R20

---

## WIP Aging

**Formula:**
```
WIP Age = Current Date - Order Start Date (for in-progress orders)
```

**Buckets:**
- 0-7 days: Normal WIP
- 7-30 days: Aging WIP
- 30-90 days: Stale WIP
- 90+ days: Stuck/abandoned

**MDO View:** `SAP_MDO_ORDER_V`

**Example calculation:**
```sql
SELECT
  CASE
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 7 THEN '0-7 days'
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 30 THEN '7-30 days'
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 90 THEN '30-90 days'
    ELSE '90+ days (stuck)'
  END AS AGE_BUCKET,
  COUNT(*) AS ORDER_COUNT
FROM "<SCHEMA>"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
  AND STATUS = 'RELEASED'
  AND ACTUAL_START_DATE IS NOT NULL
GROUP BY AGE_BUCKET
ORDER BY MIN(DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE));
```

**Reports using WIP Aging:** R14

---

## KPI Summary Table

| KPI | Formula | View(s) | World-Class | Reports |
|---|---|---|---|---|
| OEE | Availability x Performance x Quality | OEE_V, DOWNTIME_V | >85% | R01-R04 |
| Availability | (Planned - Downtime) / Planned | DOWNTIME_V | >90% | R01-R03 |
| MTBF | Uptime / Failures | DOWNTIME_V | Maximize | R02 |
| MTTR | Repair time / Failures | DOWNTIME_V | Minimize | R02-R03 |
| FPY | Good units / Units started | SFC_STEP_STATUS_V | >95% | R10 |
| OTD | On-time orders / Total orders | ORDER_SCHEDULE_V + ORDER_V | >95% | R15 |
| NC Rate | NC quantity / Total quantity | NON_CONFORMANCE_V | <1% | R05-R07 |
| Labor Capture | Logged hrs / Planned hrs | TIME_LOG_V + ORDER_SCHEDULE_V | >80% | R18 |
| Cert Compliance | Valid certs / Active certs | USER_CERTIFICATION_ASSIGNMENT_V | 100% | R19 |
| Tool Utilization | SUM(USAGE_TIME) / 60 | TOOL_USAGE_LOG_V | Varies | R20 |
| Yield | QUANTITY_GR / QUANTITY_TO_BUILD | ORDER_V | >95% | R17 |
| Scrap Rate | QUANTITY_SCRAPPED / QUANTITY_TO_BUILD | ORDER_V | <2% | R07, R17 |
| WIP Aging | Days since order start | ORDER_V | <7 days | R14 |

---

*KPI Definitions Reference | SAP DM MDO Knowledge Base | Generated 2026-12-10*
