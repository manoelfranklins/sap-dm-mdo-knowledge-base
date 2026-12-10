# MDO Views Reference

Complete reference for all 58 SAP Digital Manufacturing MDO views. Includes schema notes, key columns, soft-delete behavior, and known gotchas for the views analyzed in this knowledge base.

> Schema: `USR_<your-tenant-id>` | View prefix: `SAP_MDO_` | Total views: 58

---

## Analyzed Views (Used in Reports R01-R20)

These 15 views are covered in depth with schema notes and usage patterns.

---

### SAP_MDO_SFC_V

**Purpose:** SFC (Shop Floor Control) master data -- the production unit passport.

| Column | Type | Notes |
|---|---|---|
| SFC | NVARCHAR | Primary SFC identifier |
| PLANT | NVARCHAR | Plant code (D100, P110) |
| STATUS | NVARCHAR | IN_QUEUE, ACTIVE, DONE, SCRAPPED, HOLD |
| MATERIAL | NVARCHAR | Material number being produced |
| SHOP_ORDER | NVARCHAR | Parent production order |
| QUANTITY | NVARCHAR | SFC quantity (cast before math) |
| ACTUAL_START_DATE | TIMESTAMP | When SFC was started |
| ACTUAL_COMP_DATE | TIMESTAMP | When SFC was completed |
| ROUTING | NVARCHAR | Routing assigned to this SFC |
| ROUTING_REVISION | NVARCHAR | Routing revision |

**Soft delete:** None -- no IS_DELETED column.

**Key patterns:**
```sql
-- Count SFCs by status
SELECT STATUS, COUNT(*) FROM "<SCHEMA>"."SAP_MDO_SFC_V"
WHERE PLANT = 'D100' GROUP BY STATUS;

-- Active SFCs with age
SELECT SFC, MATERIAL, DAYS_BETWEEN(ACTUAL_START_DATE, CURRENT_DATE) AS AGE_DAYS
FROM "<SCHEMA>"."SAP_MDO_SFC_V"
WHERE PLANT = 'D100' AND STATUS = 'ACTIVE';
```

**Reports:** R08, R09

---

### SAP_MDO_SFC_STEP_STATUS_V

**Purpose:** Per-SFC, per-operation step execution data -- the core operations ledger.

| Column | Type | Notes |
|---|---|---|
| SFC | NVARCHAR | SFC identifier |
| PLANT | NVARCHAR | Plant code |
| OPERATION_ACTIVITY | NVARCHAR | Operation code (VALVE ASSEMBLY, BRAKE_TEST, etc.) |
| WORK_CENTER | NVARCHAR | Work center / resource |
| STEP_ID | NVARCHAR | Routing step identifier |
| STATUS | NVARCHAR | IN_QUEUE, ACTIVE, DONE, SCRAPPED |
| QUANTITY_IN_QUEUE | NVARCHAR | Units waiting (cast before math) |
| QUANTITY_DONE | NVARCHAR | Units completed (cast before math) |
| QUANTITY_SCRAPPED | NVARCHAR | Units scrapped (cast before math) |
| ACTUAL_START_DATE | TIMESTAMP | Step start time |
| ACTUAL_END_DATE | TIMESTAMP | Step end time |
| USER_ID | NVARCHAR | Worker who performed the step |

**Soft delete:** None -- no IS_DELETED column. Do not add IS_DELETED filter.

**Key patterns:**
```sql
-- FPY by operation
SELECT OPERATION_ACTIVITY,
  SUM(CAST(QUANTITY_DONE AS DECIMAL(18,4))) AS DONE,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS SCRAPPED,
  ROUND(SUM(CAST(QUANTITY_DONE AS DECIMAL(18,4)))
    / NULLIF(SUM(CAST(QUANTITY_IN_QUEUE AS DECIMAL(18,4))), 0) * 100, 1) AS FPY_PCT
FROM "<SCHEMA>"."SAP_MDO_SFC_STEP_STATUS_V"
WHERE PLANT = 'D100'
GROUP BY OPERATION_ACTIVITY ORDER BY FPY_PCT;
```

**Reports:** R01, R04, R10, R16

---

### SAP_MDO_SFC_HIERARCHY_V

**Purpose:** Parent-child SFC relationships for multi-level assembly traceability.

| Column | Type | Notes |
|---|---|---|
| PARENT_SFC | NVARCHAR | Parent (assembly) SFC |
| SFC | NVARCHAR | Child (component) SFC |
| COMPONENT | NVARCHAR | Component material number |
| SEQUENCE | NVARCHAR | Assembly sequence |
| BOM_COMPONENT | NVARCHAR | BOM reference |
| QUANTITY | NVARCHAR | Quantity assembled |

**CRITICAL NOTES:**
- **No PLANT column** -- cannot filter by plant directly
- **No IS_DELETED column** -- do not add this filter
- Join to SFC_V for plant context

**Key patterns:**
```sql
-- Get plant context via join
SELECT h.PARENT_SFC, h.SFC, h.COMPONENT, s.PLANT
FROM "<SCHEMA>"."SAP_MDO_SFC_HIERARCHY_V" h
JOIN "<SCHEMA>"."SAP_MDO_SFC_V" s ON h.SFC = s.SFC
WHERE s.PLANT = 'D100';
```

**Reports:** R08, R09

---

### SAP_MDO_SFC_ASSEMBLY_V

**Purpose:** Components assembled onto SFCs (as-built BOM).

| Column | Type | Notes |
|---|---|---|
| SFC | NVARCHAR | Parent SFC |
| PLANT | NVARCHAR | Plant code |
| COMPONENT_SFC | NVARCHAR | Child SFC (if tracked) |
| COMPONENT | NVARCHAR | Component material number |
| QUANTITY | NVARCHAR | Assembled quantity |
| ASSEMBLY_DATE | TIMESTAMP | When component was assembled |
| OPERATION_ACTIVITY | NVARCHAR | Operation where assembly happened |
| IS_DELETED | NVARCHAR | Soft delete flag ('true'/'false') |

**Soft delete:** Yes -- always add `WHERE IS_DELETED = 'false'`.

**Reports:** R08, R09

---

### SAP_MDO_ORDER_V

**Purpose:** Production orders with status and quantity information.

| Column | Type | Notes |
|---|---|---|
| SHOP_ORDER | NVARCHAR | Order identifier |
| PLANT | NVARCHAR | Plant code |
| MATERIAL | NVARCHAR | Material being produced |
| ORDER_TYPE | NVARCHAR | Order category |
| STATUS | NVARCHAR | RELEASED, ACTIVE, DONE, etc. |
| QUANTITY_TO_BUILD | NVARCHAR | Planned quantity (cast before math) |
| QUANTITY_GR | NVARCHAR | Goods-receipted (actual) quantity (NOT ACTUAL_GR_QTY) |
| QUANTITY_SCRAPPED | NVARCHAR | Scrapped quantity (cast before math) |
| ACTUAL_START_DATE | TIMESTAMP | Order start |
| ACTUAL_COMP_DATE | TIMESTAMP | Order completion |
| CLOSE_DATE | TIMESTAMP | Order close date |

**COLUMN NAME GOTCHA:** The goods-receipted quantity column is `QUANTITY_GR`, NOT `ACTUAL_GR_QTY`. Using the wrong name causes a column-not-found error.

**Soft delete:** None in core ORDER_V. JOIN partner ORDER_SCHEDULE_V has IS_DELETED.

**Key patterns:**
```sql
-- Yield by material
SELECT MATERIAL,
  SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) AS ACTUAL,
  SUM(CAST(QUANTITY_TO_BUILD AS DECIMAL(18,4))) AS PLANNED,
  SUM(CAST(QUANTITY_SCRAPPED AS DECIMAL(18,4))) AS SCRAPPED
FROM "<SCHEMA>"."SAP_MDO_ORDER_V"
WHERE PLANT = 'D100'
GROUP BY MATERIAL ORDER BY ACTUAL;
```

**Reports:** R07, R14, R17

---

### SAP_MDO_ORDER_SCHEDULE_V

**Purpose:** Planned dates and schedule for production orders.

| Column | Type | Notes |
|---|---|---|
| SHOP_ORDER | NVARCHAR | Order identifier (join to ORDER_V) |
| PLANT | NVARCHAR | Plant code |
| PLANNED_START_DATE | TIMESTAMP | Planned start |
| PLANNED_COMP_DATE | TIMESTAMP | Planned completion (OTD target) |
| PLANNED_DURATION | NVARCHAR | Planned duration in hours (cast before math) |
| IS_DELETED | NVARCHAR | Soft delete flag ('true'/'false') |

**Soft delete:** Yes -- always add `WHERE IS_DELETED = 'false'`.

**Reports:** R15, R18

---

### SAP_MDO_DOWNTIME_V

**Purpose:** Equipment downtime events with categories and durations.

| Column | Type | Notes |
|---|---|---|
| RESOURCE | NVARCHAR | Work center / equipment |
| PLANT | NVARCHAR | Plant code |
| DOWNTIME_TYPE | NVARCHAR | Category (BREAKDOWN, PLANNED, etc.) |
| DURATION | NVARCHAR | Downtime duration in minutes (cast before math) |
| START_DATE_TIME | TIMESTAMP | Downtime start |
| END_DATE_TIME | TIMESTAMP | Downtime end |
| REASON_CODE | NVARCHAR | Root cause code |
| IS_DELETED | NVARCHAR | Soft delete flag ('true'/'false') |

**Soft delete:** Yes -- always add `WHERE IS_DELETED = 'false'`.

**Reports:** R01, R02, R03

---

### SAP_MDO_OEE_V

**Purpose:** Pre-computed OEE components per resource and shift.

| Column | Type | Notes |
|---|---|---|
| RESOURCE | NVARCHAR | Work center |
| PLANT | NVARCHAR | Plant code |
| SHIFT | NVARCHAR | Production shift |
| AVAILABLE_TIME | NVARCHAR | Scheduled time in minutes (cast before math) |
| DOWNTIME | NVARCHAR | Downtime in minutes (cast before math) |
| TOTAL_OUTPUT | NVARCHAR | Units produced (cast before math) |
| GOOD_OUTPUT | NVARCHAR | Good units (cast before math) |
| OEE | NVARCHAR | Computed OEE % (cast before math) |

**Soft delete:** None -- no IS_DELETED column.

**Reports:** R01

---

### SAP_MDO_NON_CONFORMANCE_V

**Purpose:** Non-conformance records with defect codes and quantities.

| Column | Type | Notes |
|---|---|---|
| NC_CODE | NVARCHAR | Non-conformance code |
| PLANT | NVARCHAR | Plant code |
| SFC | NVARCHAR | Affected SFC |
| MATERIAL | NVARCHAR | Affected material |
| OPERATION_ACTIVITY | NVARCHAR | Operation where NC was raised |
| DEFECT_CODE | NVARCHAR | Defect classification |
| QUANTITY | DECIMAL | **Native DECIMAL -- no cast needed** |
| STATUS | NVARCHAR | OPEN, CLOSED, SCRAPPED, etc. |
| DISPOSITION | NVARCHAR | REWORK, SCRAP, USE_AS_IS, etc. |
| CREATED_DATE_TIME | TIMESTAMP | NC creation timestamp |

**EXCEPTION:** `QUANTITY` in this view is **native DECIMAL**, not NVARCHAR. No cast needed for SUM/AVG operations.

**Soft delete:** None in the core NC view.

**Reports:** R05, R06, R07, R11

---

### SAP_MDO_DATA_COLLECTION_V

**Purpose:** SPC parameter values collected during manufacturing operations.

| Column | Type | Notes |
|---|---|---|
| SFC | NVARCHAR | Producing SFC |
| PLANT | NVARCHAR | Plant code |
| OPERATION_ACTIVITY | NVARCHAR | Operation where DC occurred |
| DC_GROUP | NVARCHAR | Data collection group/context |
| PARAMETER_NAME | NVARCHAR | Parameter identifier |
| DC_PARAMETER_VALUE | NVARCHAR | The measured value (CAN BE NON-NUMERIC) |
| ACTUAL_COLLECTION_DATE | TIMESTAMP | Collection timestamp |
| IS_DELETED | NVARCHAR | Soft delete flag ('true'/'false') |

**CRITICAL NOTE:** `DC_PARAMETER_VALUE` can contain non-numeric text values like 'YES', 'NO', 'PASS', 'FAIL'. Never blindly CAST this column. Always check value type before aggregating.

**Soft delete:** Yes -- always add `WHERE IS_DELETED = 'false'`.

**Reports:** R12

---

### SAP_MDO_BUYOFF_V

**Purpose:** Electronic signature and quality buyoff records.

| Column | Type | Notes |
|---|---|---|
| SFC | NVARCHAR | Producing SFC |
| PLANT | NVARCHAR | Plant code |
| OPERATION_ACTIVITY | NVARCHAR | Operation requiring buyoff |
| BUYOFF_CODE | NVARCHAR | Buyoff type |
| SIGNED_BY | NVARCHAR | User who signed |
| SIGN_DATE | TIMESTAMP | Signature timestamp |
| STATUS | NVARCHAR | SIGNED, REJECTED, REQUIRED |

**Soft delete:** Check view before assuming -- verify with schema discovery.

**Reports:** R13

---

### SAP_MDO_TIME_LOG_V

**Purpose:** Worker time entries for direct labor, indirect labor, and overhead.

| Column | Type | Notes |
|---|---|---|
| PLANT | NVARCHAR | Plant code |
| WORK_CENTER | NVARCHAR | Work center (**WORK_CENTER not WORKCENTER**) |
| USER_ID | NVARCHAR | Worker identifier |
| SHOP_ORDER | NVARCHAR | Order being worked |
| TYPE | NVARCHAR | DIRECT_LABOR, INDIRECT, OVERHEAD, etc. |
| STATUS | NVARCHAR | RUNNING, STOPPED, APPROVED |
| LOGGED_TIME | NVARCHAR | Time in minutes (cast before math) |
| START_DATE_TIME | TIMESTAMP | Entry start |
| END_DATE_TIME | TIMESTAMP | Entry end |
| IS_DELETED | NVARCHAR | Soft delete flag ('true'/'false') |

**COLUMN NAME GOTCHA:** The column is `WORK_CENTER` with an underscore. The variant `WORKCENTER` without underscore will cause a column-not-found error.

**Soft delete:** Yes -- always add `WHERE IS_DELETED = 'false'`.

**Standard filter for completed labor:**
```sql
WHERE TYPE = 'DIRECT_LABOR' AND STATUS IN ('STOPPED', 'APPROVED')
```

**Reports:** R18

---

### SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V

**Purpose:** Worker certification assignments with expiry dates.

| Column | Type | Notes |
|---|---|---|
| PLANT | NVARCHAR | Plant code |
| USER_ID | NVARCHAR | Worker identifier |
| CERTIFICATION | NVARCHAR | Certification code (VALVE_ASSY, ASSEMBLY, etc.) |
| STATUS_DESCRIPTION | NVARCHAR | CERTIFIED, EXPIRED, REVOKED |
| EXPIRATION_TIMESTAMP | TIMESTAMP | Certification expiry date |
| IS_DELETED | NVARCHAR | Soft delete flag ('true'/'false') |

**Soft delete:** Yes -- always add `WHERE IS_DELETED = 'false'`.

**Reports:** R19

---

### SAP_MDO_TOOL_V

**Purpose:** Tool master data with logging configuration.

| Column | Type | Notes |
|---|---|---|
| PLANT | NVARCHAR | Plant code |
| TOOL_NUMBER | NVARCHAR | Unique tool identifier |
| TOOL_TYPE | NVARCHAR | MATERIAL_PRT, EQUIPMENT_PRT, M, E |
| DESCRIPTION | NVARCHAR | Tool description |
| LOGGING_METHOD | NVARCHAR | AUTOMATIC, MANUAL, NON_TRACKED |
| IS_BY_COUNTER | NVARCHAR | 'true' or 'false' (string) |
| IS_BY_TIME | NVARCHAR | 'true' or 'false' (string) |
| AUTO_METHOD_COUNTER_COUNT_BY_TYPE | NVARCHAR | SFC, OPERATION, etc. |
| AUTO_METHOD_COUNTER_BASE_COUNT | NVARCHAR | Trigger interval for counter |
| AUTO_METHOD_TIME_COUNT_BY_TYPE | NVARCHAR | SFC, OPERATION, etc. |
| AUTO_METHOD_TIME_BASE_COUNT | NVARCHAR | Minutes per trigger event |
| PRT_NUMBER | NVARCHAR | Production resource/tool number |

**Soft delete:** None in core TOOL_V.

**Reports:** R20

---

### SAP_MDO_TOOL_USAGE_LOG_V

**Purpose:** Per-SFC tool usage records with time and operation count.

| Column | Type | Notes |
|---|---|---|
| PLANT | NVARCHAR | Plant code |
| TOOL_NUMBER | NVARCHAR | Tool identifier (join to TOOL_V) |
| SFC | NVARCHAR | Producing SFC |
| RESOURCE | NVARCHAR | Work center |
| OPERATION_ACTIVITY | NVARCHAR | Operation code |
| LOGGING_METHOD | NVARCHAR | AUTOMATIC, MANUAL |
| USAGE_COUNT | NVARCHAR | Number of operations in this entry (cast before math) |
| USAGE_TIME | NVARCHAR | **MINUTES** (not seconds) -- divide by 60 for hours |
| STARTED_AT | TIMESTAMP | Usage start |
| ENDED_AT | TIMESTAMP | Usage end |

**CRITICAL NOTE:** `USAGE_TIME` is in **minutes**. This is different from most time-storage systems that use seconds. Always divide by 60 for hours.

**Soft delete:** None -- no IS_DELETED column.

**Reports:** R20

---

## All 58 MDO Views (Quick Reference)

```
SAP_MDO_BILL_OF_MATERIAL_V          -- BOM components for materials
SAP_MDO_BUYOFF_V                     -- Electronic signature records
SAP_MDO_CAPACITY_V                   -- Work center capacity definitions
SAP_MDO_CHANGE_RECORD_V              -- Engineering change records
SAP_MDO_CONFIGURATION_V              -- Plant configuration parameters
SAP_MDO_CUSTOM_DATA_V               -- Custom data fields (extensions)
SAP_MDO_DATA_COLLECTION_V           -- SPC parameter readings (IS_DELETED)
SAP_MDO_DATA_FIELD_V                -- Data field definitions
SAP_MDO_DISPATCH_LIST_V             -- Active dispatch queue
SAP_MDO_DOCUMENT_V                  -- Document attachments
SAP_MDO_DOWNTIME_V                  -- Equipment downtime (IS_DELETED)
SAP_MDO_EWM_TRANSFER_ORDER_V       -- EWM warehouse transfer orders
SAP_MDO_GRN_V                       -- Goods receipt notes
SAP_MDO_INSPECTION_LOT_V           -- Quality inspection lots
SAP_MDO_INVENTORY_V                 -- Component inventory levels
SAP_MDO_MATERIAL_V                  -- Material master
SAP_MDO_NC_DISPOSITION_V           -- NC disposition decisions
SAP_MDO_NON_CONFORMANCE_V          -- Non-conformance records
SAP_MDO_OEE_V                       -- Computed OEE components (no IS_DELETED)
SAP_MDO_OPERATION_V                 -- Operation definitions
SAP_MDO_ORDER_SCHEDULE_V            -- Order planned dates (IS_DELETED)
SAP_MDO_ORDER_V                     -- Production orders
SAP_MDO_PLANT_PARAMETER_V          -- Plant-level configuration
SAP_MDO_POD_SELECTION_CRITERIA_V   -- POD (Point of Display) criteria
SAP_MDO_PRODUCTION_VERSION_V       -- Production version records
SAP_MDO_RESOURCE_V                  -- Work center / resource master
SAP_MDO_RESOURCE_TYPE_V            -- Resource type definitions
SAP_MDO_ROUTING_V                   -- Routing definitions
SAP_MDO_ROUTING_STEP_V             -- Routing step detail
SAP_MDO_SFC_ASSEMBLY_V             -- As-built component assembly (IS_DELETED)
SAP_MDO_SFC_HIERARCHY_V            -- Parent-child SFC (no PLANT, no IS_DELETED)
SAP_MDO_SFC_STEP_STATUS_V          -- Per-operation step data (no IS_DELETED)
SAP_MDO_SFC_V                       -- SFC master (no IS_DELETED)
SAP_MDO_SHIFT_V                     -- Shift definitions
SAP_MDO_SHOP_ORDER_DEMAND_V        -- Order demand signals
SAP_MDO_SIGNATURE_LOG_V            -- Electronic signature audit log
SAP_MDO_SKILL_GROUP_V              -- Skill group definitions
SAP_MDO_SPECIAL_INSTRUCTION_V      -- Special manufacturing instructions
SAP_MDO_SUBCONTRACT_ORDER_V        -- Subcontract processing orders
SAP_MDO_TIME_LOG_V                  -- Labor time entries (IS_DELETED)
SAP_MDO_TOOL_GROUP_V               -- Tool group definitions
SAP_MDO_TOOL_NUMBER_V              -- Tool number registry
SAP_MDO_TOOL_USAGE_LOG_V           -- Tool usage records (no IS_DELETED)
SAP_MDO_TOOL_V                      -- Tool master (no IS_DELETED in main)
SAP_MDO_TRANSFER_ORDER_V           -- Internal transfer orders
SAP_MDO_UOM_CONVERSION_V           -- Unit of measure conversions
SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V -- Worker certifications (IS_DELETED)
SAP_MDO_USER_GROUP_V               -- User group membership
SAP_MDO_USER_V                      -- User master
SAP_MDO_VARIANT_CONFIGURATION_V    -- Variant configuration data
SAP_MDO_WORK_CENTER_V              -- Work center details
SAP_MDO_WORK_INSTRUCTION_V         -- Work instruction attachments
SAP_MDO_WORKORDER_OPERATION_V      -- Work order operation details
SAP_MDO_WS_ALERT_V                 -- Workstation alert records
SAP_MDO_WS_CONFIG_V                -- Workstation configuration
SAP_MDO_WS_NOTIFICATION_V         -- Workstation notifications
SAP_MDO_WS_SESSION_V               -- Workstation session records
```

---

## Soft Delete Summary

| IS_DELETED = 'false' required | No IS_DELETED column |
|---|---|
| SAP_MDO_DOWNTIME_V | SAP_MDO_SFC_STEP_STATUS_V |
| SAP_MDO_SFC_ASSEMBLY_V | SAP_MDO_SFC_V |
| SAP_MDO_DATA_COLLECTION_V | SAP_MDO_OEE_V |
| SAP_MDO_ORDER_SCHEDULE_V | SAP_MDO_TOOL_USAGE_LOG_V |
| SAP_MDO_TIME_LOG_V | SAP_MDO_SFC_HIERARCHY_V |
| SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V | (and many others) |

---

*MDO Views Reference | SAP DM MDO Knowledge Base | Generated 2026-12-10*
