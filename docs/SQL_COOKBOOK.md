# SQL Cookbook: SAP DM MDO Query Patterns

Reusable query patterns, essential gotchas, and copy-paste templates for querying SAP DM MDO views.

---

## Foundational Patterns

### Pattern 0: Schema Discovery

Always start by confirming your schema name. Never hardcode it without verification.

```sql
-- Step 1: Find your MDO schema
SELECT SCHEMA_NAME
FROM SYS.SCHEMAS
WHERE SCHEMA_NAME LIKE 'USR_%';
-- Returns: USR_BV7CJNS1HZ7TSX919BW2O7FDE (or your tenant-specific ID)

-- Step 2: Confirm views exist
SELECT COUNT(*) AS MDO_VIEW_COUNT
FROM SYS.VIEWS
WHERE SCHEMA_NAME = '<YOUR_SCHEMA>'
  AND VIEW_NAME LIKE 'SAP_MDO_%';
-- Should return 58

-- Step 3: List all views
SELECT VIEW_NAME
FROM SYS.VIEWS
WHERE SCHEMA_NAME = '<YOUR_SCHEMA>'
  AND VIEW_NAME LIKE 'SAP_MDO_%'
ORDER BY VIEW_NAME;
```

> **Note:** `SYS.VIEWS` uses column `VIEW_NAME` (not `TABLE_NAME`).

---

### Pattern 1: Safe Numeric Aggregation

**The rule:** Every numeric column in MDO views is NVARCHAR. Cast before any arithmetic.

```sql
-- WRONG: will silently fail or give wrong results
SELECT SUM(QUANTITY_GR), AVG(DURATION) FROM ...;

-- CORRECT: always cast
SELECT
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS TOTAL_GR,
  ROUND(AVG(CAST(DURATION AS DECIMAL(18,4))), 1) AS AVG_DURATION
FROM "<SCHEMA>"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100';
```

**Columns confirmed to be NVARCHAR requiring CAST:**
- `QUANTITY_GR`, `QUANTITY_TO_BUILD`, `QUANTITY_SCRAPPED` (ORDER_V)
- `DURATION` (DOWNTIME_V)
- `LOGGED_TIME` (TIME_LOG_V)
- `USAGE_TIME`, `USAGE_COUNT` (TOOL_USAGE_LOG_V)
- `QUANTITY_IN_QUEUE`, `QUANTITY_DONE`, `QUANTITY_SCRAPPED` (SFC_STEP_STATUS_V)
- `PLANNED_DURATION` (ORDER_SCHEDULE_V)

**Exception -- native DECIMAL (no cast needed):**
- `QUANTITY` in NON_CONFORMANCE_V

**Exception -- may contain text (never blindly cast):**
- `DC_PARAMETER_VALUE` in DATA_COLLECTION_V (can contain 'YES', 'NO', etc.)

```sql
-- DATA_COLLECTION_V: check value type before aggregating
SELECT DC_GROUP, PARAMETER_NAME,
  COUNT(*) AS TOTAL_READINGS,
  COUNT(CASE WHEN DC_PARAMETER_VALUE NOT LIKE '%[^0-9.]%' THEN 1 END) AS NUMERIC_READINGS
FROM "<SCHEMA>"."SAP_MDO_DATA_COLLECTION_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
GROUP BY DC_GROUP, PARAMETER_NAME;
```

---

### Pattern 2: Soft Delete Filtering

Always filter IS_DELETED for views that have it. Never assume records are clean.

```sql
-- Views with IS_DELETED -- always add WHERE IS_DELETED='false'
SELECT * FROM "<SCHEMA>"."SAP_MDO_DOWNTIME_V" WHERE IS_DELETED = 'false';
SELECT * FROM "<SCHEMA>"."SAP_MDO_SFC_ASSEMBLY_V" WHERE IS_DELETED = 'false';
SELECT * FROM "<SCHEMA>"."SAP_MDO_DATA_COLLECTION_V" WHERE IS_DELETED = 'false';
SELECT * FROM "<SCHEMA>"."SAP_MDO_ORDER_SCHEDULE_V" WHERE IS_DELETED = 'false';
SELECT * FROM "<SCHEMA>"."SAP_MDO_TIME_LOG_V" WHERE IS_DELETED = 'false';
```

**Views WITHOUT IS_DELETED -- do NOT add this filter:**
```sql
-- These views have no IS_DELETED column -- adding it causes an error
SELECT * FROM "<SCHEMA>"."SAP_MDO_SFC_STEP_STATUS_V";   -- No IS_DELETED
SELECT * FROM "<SCHEMA>"."SAP_MDO_SFC_V";                -- No IS_DELETED
SELECT * FROM "<SCHEMA>"."SAP_MDO_OEE_V";               -- No IS_DELETED
SELECT * FROM "<SCHEMA>"."SAP_MDO_TOOL_USAGE_LOG_V";    -- No IS_DELETED
SELECT * FROM "<SCHEMA>"."SAP_MDO_SFC_HIERARCHY_V";     -- No IS_DELETED (and no PLANT)
```

---

### Pattern 3: Time Log Queries

The TIME_LOG_V has specific column names and filter requirements.

```sql
-- Direct labor hours by work center (completed entries only)
SELECT
  WORK_CENTER,          -- Column is WORK_CENTER (NOT "WORKCENTER")
  USER_ID,
  SUM(CAST(LOGGED_TIME AS DECIMAL(18,4))) / 60 AS TOTAL_HRS,
  COUNT(*) AS ENTRY_COUNT
FROM "<SCHEMA>"."SAP_MDO_TIME_LOG_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND TYPE = 'DIRECT_LABOR'
  AND STATUS IN ('STOPPED', 'APPROVED')  -- completed entries only
GROUP BY WORK_CENTER, USER_ID
ORDER BY TOTAL_HRS DESC;
```

> **Column name gotcha:** The column is `WORK_CENTER` with an underscore. `WORKCENTER` without the underscore will fail.

> **Status filter:** `RUNNING` entries are still in progress. For completed labor, use `STOPPED` or `APPROVED`.

---

### Pattern 4: Order Quantity Columns

ORDER_V has specific column names for quantities. Using wrong names is a common error.

```sql
-- Production order completion analysis
SELECT
  MATERIAL,
  ORDER_TYPE,
  COUNT(*) AS ORDER_COUNT,
  SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))) AS PLANNED_QTY,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS ACTUAL_QTY,     -- NOT ACTUAL_GR_QTY
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS SCRAPPED,
  ROUND(
    SUM(CAST(QUANTITY_GR AS DECIMAL(18,4)))
    / NULLIF(SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))), 0) * 100,
    1) AS YIELD_PCT
FROM "<SCHEMA>"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
GROUP BY MATERIAL, ORDER_TYPE
ORDER BY YIELD_PCT ASC;
```

> **Column name gotcha:** Use `QUANTITY_GR` (not `ACTUAL_GR_QTY`). The incorrect name will cause a column-not-found error.

---

### Pattern 5: Tool Usage Analysis

TOOL_USAGE_LOG_V stores time in minutes. Always convert to hours for readability.

```sql
-- Top tools by total usage hours, joined with tool master
SELECT
  t.TOOL_NUMBER,
  t.DESCRIPTION,
  t.TOOL_TYPE,
  t.LOGGING_METHOD,                    -- AUTOMATIC, MANUAL, NON_TRACKED
  t.IS_BY_COUNTER,                     -- 'true' or 'false' (string)
  t.IS_BY_TIME,
  COUNT(ul.TOOL_NUMBER) AS LOG_ENTRIES,
  SUM(ul.USAGE_COUNT) AS TOTAL_OPS,
  ROUND(SUM(ul.USAGE_TIME) / 60, 1) AS TOTAL_HRS  -- USAGE_TIME is in MINUTES
FROM "<SCHEMA>"."SAP_MDO_TOOL_V" t
JOIN "<SCHEMA>"."SAP_MDO_TOOL_USAGE_LOG_V" ul
  ON t.TOOL_NUMBER = ul.TOOL_NUMBER AND t.PLANT = ul.PLANT
WHERE t.PLANT = 'D100'
GROUP BY t.TOOL_NUMBER, t.DESCRIPTION, t.TOOL_TYPE, t.LOGGING_METHOD,
         t.IS_BY_COUNTER, t.IS_BY_TIME
ORDER BY TOTAL_HRS DESC;
```

> **Time unit gotcha:** `USAGE_TIME` is in **minutes**, not seconds. Divide by 60 for hours. This is different from most time columns in other systems which use seconds.

---

### Pattern 6: SFC Hierarchy Traversal

SFC_HIERARCHY_V has unusual constraints: no PLANT column and no IS_DELETED.

```sql
-- Find all child SFCs assembled under a parent SFC
SELECT
  PARENT_SFC,
  SFC,
  COMPONENT,
  SEQUENCE
FROM "<SCHEMA>"."SAP_MDO_SFC_HIERARCHY_V"
WHERE PARENT_SFC = 'SFC-123456';
-- Note: NO PLANT filter here -- the view has no PLANT column

-- To add plant context, join to SFC_V
SELECT h.PARENT_SFC, h.SFC, h.COMPONENT, s.PLANT
FROM "<SCHEMA>"."SAP_MDO_SFC_HIERARCHY_V" h
JOIN "<SCHEMA>"."SAP_MDO_SFC_V" s ON h.SFC = s.SFC
WHERE s.PLANT = 'D100';
```

> **SFC_HIERARCHY_V gotcha:** This view has NO PLANT column and NO IS_DELETED column. Do not add either to your WHERE clause.

---

### Pattern 7: Certification Expiry Analysis

Certification expiry is a string timestamp comparison against CURRENT_TIMESTAMP.

```sql
-- Expired certifications with days overdue
SELECT
  USER_ID,
  CERTIFICATION,
  STATUS_DESCRIPTION,
  EXPIRATION_TIMESTAMP,
  DAYS_BETWEEN(EXPIRATION_TIMESTAMP, CURRENT_TIMESTAMP) AS DAYS_EXPIRED
FROM "<SCHEMA>"."SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND STATUS_DESCRIPTION = 'CERTIFIED'
  AND EXPIRATION_TIMESTAMP < CURRENT_TIMESTAMP
ORDER BY DAYS_EXPIRED DESC;

-- Certifications expiring within 90 days (renewal pipeline)
SELECT
  USER_ID,
  CERTIFICATION,
  EXPIRATION_TIMESTAMP,
  DAYS_BETWEEN(CURRENT_TIMESTAMP, EXPIRATION_TIMESTAMP) AS DAYS_REMAINING
FROM "<SCHEMA>"."SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
  AND STATUS_DESCRIPTION = 'CERTIFIED'
  AND EXPIRATION_TIMESTAMP > CURRENT_TIMESTAMP
  AND EXPIRATION_TIMESTAMP < ADD_DAYS(CURRENT_TIMESTAMP, 90)
ORDER BY DAYS_REMAINING ASC;
```

---

### Pattern 8: First Pass Yield by Operation

FPY computed from SFC_STEP_STATUS_V -- no IS_DELETED needed.

```sql
SELECT
  OPERATION_ACTIVITY,
  SUM(CAST(QUANTITY_IN_QUEUE AS DECIMAL(18,4))) AS UNITS_IN,
  SUM(CAST(QUANTITY_DONE AS DECIMAL(18,4))) AS UNITS_DONE,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS UNITS_SCRAPPED,
  ROUND(
    SUM(CAST(QUANTITY_DONE AS DECIMAL(18,4)))
    / NULLIF(SUM(CAST(QUANTITY_IN_QUEUE AS DECIMAL(18,4))), 0) * 100,
    1) AS FPY_PCT,
  ROUND(
    SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4)))
    / NULLIF(SUM(CAST(QUANTITY_IN_QUEUE AS DECIMAL(18,4))), 0) * 100,
    1) AS SCRAP_PCT
FROM "<SCHEMA>"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
  -- No IS_DELETED here -- this view does not have that column
GROUP BY OPERATION_ACTIVITY
ORDER BY FPY_PCT ASC;
```

---

### Pattern 9: Downtime MTBF/MTTR

```sql
SELECT
  RESOURCE,
  COUNT(*) AS FAILURE_COUNT,
  ROUND(SUM(CAST(DURATION AS DECIMAL(18,4))) / 60, 1) AS TOTAL_DOWNTIME_HRS,
  ROUND(AVG(CAST(DURATION AS DECIMAL(18,4))) / 60, 1) AS MTTR_HRS,
  -- MTBF requires knowing the total calendar time (plant schedule)
  -- This example uses 2000 hours as a placeholder
  ROUND((2000 - SUM(CAST(DURATION AS DECIMAL(18,4))) / 60) / NULLIF(COUNT(*), 0), 1) AS MTBF_HRS
FROM "<SCHEMA>"."SAP_MDO_DOWNTIME_V"
WHERE PLANT = 'D100'
  AND IS_DELETED = 'false'
GROUP BY RESOURCE
ORDER BY TOTAL_DOWNTIME_HRS DESC;
```

---

### Pattern 10: WIP Aging Buckets

```sql
SELECT
  CASE
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 7 THEN '0-7 days (normal)'
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 30 THEN '8-30 days (aging)'
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 90 THEN '31-90 days (stale)'
    ELSE '90+ days (stuck)'
  END AS AGE_BUCKET,
  COUNT(*) AS ORDER_COUNT,
  SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))) AS TOTAL_UNITS_PLANNED
FROM "<SCHEMA>"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
  AND STATUS IN ('RELEASED', 'ACTIVE')
  AND ACTUAL_START_DATE IS NOT NULL
GROUP BY
  CASE
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 7 THEN '0-7 days (normal)'
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 30 THEN '8-30 days (aging)'
    WHEN DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) <= 90 THEN '31-90 days (stale)'
    ELSE '90+ days (stuck)'
  END;
```

---

## Gotcha Reference Index

| # | Gotcha | Rule |
|---|---|---|
| G1 | Numeric fields are NVARCHAR | Always CAST before arithmetic |
| G2 | QUANTITY in NON_CONFORMANCE_V | Native DECIMAL -- no cast needed |
| G3 | DC_PARAMETER_VALUE can be text | Never blindly cast; check for 'YES'/'NO' first |
| G4 | SFC_STEP_STATUS_V | No IS_DELETED column |
| G5 | SFC_V | No IS_DELETED column |
| G6 | OEE_V | No IS_DELETED column |
| G7 | TOOL_USAGE_LOG_V | No IS_DELETED column |
| G8 | SFC_HIERARCHY_V | No PLANT column AND no IS_DELETED |
| G9 | TIME_LOG_V column name | WORK_CENTER (not WORKCENTER) |
| G10 | ORDER_V quantity column | QUANTITY_GR (not ACTUAL_GR_QTY) |
| G11 | TOOL_USAGE_LOG_V time unit | Minutes (not seconds) -- divide by 60 for hours |
| G12 | SYS.VIEWS column name | VIEW_NAME (not TABLE_NAME) |
| G13 | IS_DELETED filter value | Use string 'false' (not boolean FALSE) |
| G14 | Division by zero | Use NULLIF(denominator, 0) in all divisions |
| G15 | Soft-delete views | DOWNTIME_V, SFC_ASSEMBLY_V, DATA_COLLECTION_V, ORDER_SCHEDULE_V, TIME_LOG_V |

---

*SQL Cookbook | SAP DM MDO Knowledge Base | Generated 2026-12-10*
