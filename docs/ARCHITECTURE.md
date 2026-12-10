# Architecture: SAP Digital Manufacturing and MDO Data Flow

## What is SAP Digital Manufacturing?

SAP Digital Manufacturing (SAP DM) is SAP's cloud-native Manufacturing Execution System (MES), running on SAP BTP (Business Technology Platform). It manages the full production lifecycle from order release through final goods receipt:

```
ERP (S/4HANA / ECC)
        |
   Production Orders
        |
        v
SAP Digital Manufacturing (MES Layer)
  - Shop Floor Control (SFCs)
  - Routings and Operations
  - Work Centers and Resources
  - Quality Management (NC, Buyoffs, DC)
  - Labor and Tool Tracking
  - Traceability (Assembly, Genealogy)
        |
   Real-time Events
        |
        v
SAP HANA Cloud (Persistence Layer)
  - 58 SAP_MDO_*_V views
  - Schema: USR_<tenant-id>
  - Full process data, unfiltered
```

## Key SAP DM Concepts

### Shop Floor Control (SFC)

The SFC is SAP DM's primary tracking unit -- a unique serial number assigned to each production unit (or batch) as it moves through the routing. Think of it as the "passport" for a unit through production:

- One SFC = one production unit (discrete) or one batch (process)
- Each SFC has a status: `IN_QUEUE`, `ACTIVE`, `DONE`, `SCRAPPED`
- SFCs are routed through **Operations** at **Work Centers** (Resources)
- Each operation on each SFC creates a step status record in `SFC_STEP_STATUS_V`

### Routings and Operations

A routing defines the manufacturing steps for a material:
- **Routing**: ordered list of operations (e.g., BRAKE_ASSEMBLY -> BRAKE_TEST -> PAINT)
- **Operation**: a logical process step with standard time, required certifications, data collection points
- **Work Center / Resource**: the physical or logical machine/station where the operation runs

### Manufacturing Data Objects (MDOs)

MDOs are SAP DM's pre-built analytics views. Rather than exposing raw table structures (which change with each release), SAP provides 58 stable views that aggregate and join the internal tables into query-friendly shapes:

```
Raw SAP DM Internal Tables
(complex, release-dependent, not documented)
           |
           v
58 SAP_MDO_*_V Views
(stable, documented, query-friendly)
           |
           v
Your Analytics / Reports
```

The MDO schema is a HANA schema named `USR_<tenant-specific-id>`. All 58 views live in this schema.

## MDO View Categories

The 58 views fall into logical categories:

### Production Execution
| View | Purpose |
|---|---|
| `SAP_MDO_SFC_V` | SFC master: status, material, order, plant, timestamps |
| `SAP_MDO_SFC_STEP_STATUS_V` | Per-SFC, per-operation step execution data |
| `SAP_MDO_SFC_HIERARCHY_V` | Parent-child SFC relationships (sub-assemblies) |
| `SAP_MDO_SFC_ASSEMBLY_V` | Components assembled onto each SFC |
| `SAP_MDO_ORDER_V` | Production orders: status, quantities, material |
| `SAP_MDO_ORDER_SCHEDULE_V` | Planned dates and schedule for orders |

### Quality Management
| View | Purpose |
|---|---|
| `SAP_MDO_NON_CONFORMANCE_V` | Non-conformance records with defect codes and quantities |
| `SAP_MDO_DATA_COLLECTION_V` | SPC parameter values collected during operations |
| `SAP_MDO_BUYOFF_V` | Electronic signature and buyoff records |

### Equipment and OEE
| View | Purpose |
|---|---|
| `SAP_MDO_OEE_V` | Computed OEE components (Availability, Performance, Quality) |
| `SAP_MDO_DOWNTIME_V` | Equipment downtime records with categories and durations |

### Labor and Tooling
| View | Purpose |
|---|---|
| `SAP_MDO_TIME_LOG_V` | Worker time entries (direct labor, indirect, etc.) |
| `SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V` | Worker certification assignments and expiry |
| `SAP_MDO_TOOL_V` | Tool master: type, logging method, life tracking config |
| `SAP_MDO_TOOL_USAGE_LOG_V` | Per-SFC tool usage records with time and count |

## How Data Flows Through MDO Views

```
Production Order Created (ERP)
    -> SAP_MDO_ORDER_V (order status = RELEASED)
    -> SAP_MDO_ORDER_SCHEDULE_V (planned dates)

SFC Started at Work Center
    -> SAP_MDO_SFC_V (status = ACTIVE)
    -> SAP_MDO_SFC_STEP_STATUS_V (new step record)

Operator Logs Time
    -> SAP_MDO_TIME_LOG_V (TYPE=DIRECT_LABOR, STATUS=RUNNING)
    -> on sign-off: STATUS=STOPPED or APPROVED

Component Assembled
    -> SAP_MDO_SFC_ASSEMBLY_V (IS_DELETED=false)

Data Collection Point Hit
    -> SAP_MDO_DATA_COLLECTION_V (parameter values recorded)

Non-Conformance Raised
    -> SAP_MDO_NON_CONFORMANCE_V (defect code, quantity, status)

Tool Used
    -> SAP_MDO_TOOL_USAGE_LOG_V (USAGE_TIME in minutes, USAGE_COUNT)

Equipment Downtime Event
    -> SAP_MDO_DOWNTIME_V (IS_DELETED=false, duration, category)

SFC Completed
    -> SAP_MDO_SFC_V (status = DONE)
    -> SAP_MDO_SFC_STEP_STATUS_V (ACTUAL_END_DATE populated)
    -> SAP_MDO_ORDER_V (QUANTITY_GR increments)
```

## Connecting to the MDO Schema

### Option 1: SAP HANA Database Explorer

Available directly from SAP BTP. Connect to your HANA Cloud instance and query the `USR_*` schema.

### Option 2: JDBC/ODBC Clients

SAP HANA provides standard JDBC and ODBC drivers. Use any SQL client (DBeaver, DataGrip, etc.) with:
- Host: `<your-hana-instance>.hanacloud.ondemand.com`
- Port: `443`
- Driver: `ngdbc.jar` (SAP HANA JDBC driver)

### Option 3: MCP Server (AI/LLM Integration)

The `DM_ICDI20_MDO` MCP server provides tool-based SQL execution for AI assistants (Claude Code, etc.):

```bash
# Start the token-refresh stdio proxy
~/Desktop/dm-icdi20-connector/start.sh

# Configure in Claude Code settings.json
{
  "mcpServers": {
    "DM_ICDI20_MDO": {
      "command": "...",
      "args": [...]
    }
  }
}
```

## Schema Discovery

```sql
-- Find your MDO schema
SELECT SCHEMA_NAME
FROM SYS.SCHEMAS
WHERE SCHEMA_NAME LIKE 'USR_%';

-- List all 58 MDO views
SELECT VIEW_NAME
FROM SYS.VIEWS
WHERE SCHEMA_NAME = '<YOUR_SCHEMA>'
  AND VIEW_NAME LIKE 'SAP_MDO_%'
ORDER BY VIEW_NAME;

-- Count views
SELECT COUNT(*) FROM SYS.VIEWS
WHERE SCHEMA_NAME = '<YOUR_SCHEMA>'
  AND VIEW_NAME LIKE 'SAP_MDO_%';
```

## Soft Deletes

SAP DM uses soft deletion for most records. Rather than physically removing rows, deleted records are flagged with `IS_DELETED='true'`. Always filter these out:

```sql
-- Correct: filter soft-deleted records
SELECT * FROM "<SCHEMA>"."SAP_MDO_DOWNTIME_V"
WHERE IS_DELETED = 'false';

-- Wrong: returns deleted records too
SELECT * FROM "<SCHEMA>"."SAP_MDO_DOWNTIME_V";
```

**Views with IS_DELETED column:** DOWNTIME_V, SFC_ASSEMBLY_V, DATA_COLLECTION_V, ORDER_SCHEDULE_V, TIME_LOG_V

**Views WITHOUT IS_DELETED (do not add this filter):** SFC_STEP_STATUS_V, SFC_V, OEE_V, TOOL_USAGE_LOG_V, SFC_HIERARCHY_V

## Numeric Field Storage

A critical architectural decision in MDO views: **most numeric fields are stored as NVARCHAR**. This is intentional -- it accommodates units-of-measure flexibility and avoids null-handling complexity. The consequence is that all arithmetic requires explicit casting:

```sql
-- Wrong: will fail or produce wrong results for arithmetic
SELECT SUM(QUANTITY_GR) FROM ...;

-- Correct: cast first
SELECT SUM(CAST(QUANTITY_GR AS DECIMAL(18,4))) FROM ...;
```

**Exceptions:**
- `QUANTITY` in `NON_CONFORMANCE_V` is DECIMAL natively
- `DC_PARAMETER_VALUE` in `DATA_COLLECTION_V` can contain non-numeric text (e.g., 'YES', 'NO') -- never blindly cast this column; filter first

---

*Architecture documentation for SAP DM MDO Knowledge Base | Generated 2026-12-10*
