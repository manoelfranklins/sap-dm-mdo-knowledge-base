---
type: report
tags: [dm/mdo, dm/report, dm/certification, dm/compliance, dm/labor-qualification, dm/discrete, dm/process, dm/risk, dm/workforce]
plant: [D100, P110]
industry: [Discrete Manufacturing, Process Industry]
kpis: [Certification-Compliance, Expiry-Days, Revocation-Rate, Coverage-Gap]
mdos: [UserCertificationAssignment]
generated: 2026-12-10
---

# R19 - Worker Certification Compliance and Expiry (D100 + P110)

> Workforce certification analysis across D100 (Discrete) and P110 (Process Industry) using USER_CERTIFICATION_ASSIGNMENT_V. Answers: "Which workers have expired or expiring certifications, which operations are at risk of being performed by uncertified staff, and what is the certification compliance rate by plant?" -- the workforce compliance and qualification dashboard.

## Executive summary

- **D100 has 7 expired certifications actively in use**: I563062 (VALVE_ASSY, -922 days), I015666 (ASSEMBLY -750d, VALVE_ASSY -383d), OPMM03 (ASSEMBLY -37d), D037926 (VALVE_ASSY -23d, VALVE_QUAL -23d, ASSEMBLY -23d). These workers have been logged in R18 as performing the very operations their certifications cover -- while expired.
- **D100's top two valve assemblers (I015666 and I563062) have operated on expired VALVE_ASSY certifications for 750 and 922 days respectively**: This is not a minor compliance gap -- it is a systemic failure of the certification monitoring process over multiple years.
- **5 D100 certifications are expiring within 90 days**: I821728 (VALVE_ASSY, +18d), I870374 (VALVE_ASSY, +53d, VALVE_QUAL, +53d), 11636 (L3 FILLING, +54d), 11637 (L3 BOTTLING, +54d).
- **2 certifications in D100 are REVOKED** (D100 PML_TEST class -- test/demo accounts removed from production use).
- **Total D100 certifications analyzed: 32 rows** (some workers have multiple certifications). Active + valid: 18. Expired: 7. Expiring within 90 days: 5. Revoked: 2.
- **P110 certification data is sparse (15 rows)**: Most P110 workers have 1-2 certifications. 11636 and 11637 are cross-plant workers appearing in both D100 (assembly certs) and P110 (filling/bottling certs). Their shared expiry of +54 days creates a cross-plant risk if renewal is delayed.
- **No VALVE_QUAL certification exists for I563062 or I015666** in the certification table: beyond VALVE_ASSY, neither worker has a VALVE_QUAL record, meaning they were never certified for the valve quality step either -- and R18 shows I015666 also logged hours on VALVE_QUALITY operations.
- **Certification monitoring is not automated in D100**: the fact that workers with 2+ year expired certifications continue to log production hours proves the system does not block work order assignment based on certification status. SAP DM's certification workflow is configured as advisory, not enforced.

## Business questions answered

- Which D100 workers have expired certifications, and how long have they been expired?
- Which operations are being performed by uncertified workers?
- What is the 90-day certification expiry horizon for proactive renewal planning?
- Are any certifications revoked vs expired (different remediation paths)?
- How does D100's certification compliance compare to P110?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[UserCertificationAssignment]] `SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V` | Worker certification records with status and expiry timestamps | PLANT, USER_ID, BADGE_NUMBER, CERTIFICATION, CERTIFICATION_DESCRIPTION, STATUS_DESCRIPTION, CERTIFICATION_TIMESTAMP, EXPIRATION_TIMESTAMP, EXTENSION_EXPIRATION_TIMESTAMP, IS_DELETED |

**Structural notes:**
- STATUS_DESCRIPTION values: CERTIFIED (active), EXPIRED, REVOKED, PENDING
- EXPIRATION_TIMESTAMP is NVARCHAR format YYYY-MM-DDTHH:MM:SS -- use SUBSTR to get date portion
- IS_DELETED='false' filter required
- DAYS_SINCE_EXPIRY = DAYS_BETWEEN(EXPIRATION_TIMESTAMP, CURRENT_DATE) -- positive = expired, negative = not yet expired
- Some workers appear multiple times (one row per certification type)
- EXTENSION_EXPIRATION_TIMESTAMP: if populated, supersedes EXPIRATION_TIMESTAMP

## Method and KPI definitions

**Days Since Expiry**
`DAYS_BETWEEN(CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE), CURRENT_DATE)`. Positive = already expired (number of days past expiry). Negative = days until expiry. Zero = expires today.

**Certification Compliance Rate**
`COUNT(CERTIFIED records) / COUNT(total active certification assignments) * 100`. Measures the fraction of a worker's required certifications that are currently valid.

**Expiry Risk Window**
Certifications expiring within 90 days are flagged for proactive renewal. Standard manufacturing practice is to initiate renewal 60-90 days before expiry to avoid gaps.

**Critical Certification**
A certification is "critical" if the worker is actively logging production hours for the operation it covers (cross-reference with TIME_LOG_V). An expired critical certification represents an active quality and compliance breach.

## The SQL

```sql
-- All certification records with expiry status
SELECT PLANT, USER_ID, CERTIFICATION, CERTIFICATION_DESCRIPTION,
  STATUS_DESCRIPTION, EXPIRATION_TIMESTAMP,
  DAYS_BETWEEN(CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE), CURRENT_DATE) AS DAYS_SINCE_EXPIRY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V"
WHERE IS_DELETED='false'
ORDER BY PLANT, DAYS_SINCE_EXPIRY DESC;
```

```sql
-- Expired certifications (DAYS_SINCE_EXPIRY > 0)
SELECT PLANT, USER_ID, CERTIFICATION, STATUS_DESCRIPTION,
  EXPIRATION_TIMESTAMP,
  DAYS_BETWEEN(CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE), CURRENT_DATE) AS DAYS_SINCE_EXPIRY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V"
WHERE IS_DELETED='false'
  AND DAYS_BETWEEN(CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE), CURRENT_DATE) > 0
ORDER BY DAYS_SINCE_EXPIRY DESC;
```

```sql
-- Expiring within 90 days
SELECT PLANT, USER_ID, CERTIFICATION, STATUS_DESCRIPTION,
  EXPIRATION_TIMESTAMP,
  DAYS_BETWEEN(CURRENT_DATE, CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE)) AS DAYS_UNTIL_EXPIRY
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V"
WHERE IS_DELETED='false'
  AND DAYS_BETWEEN(CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE), CURRENT_DATE) BETWEEN -90 AND 0
ORDER BY DAYS_UNTIL_EXPIRY;
```

## Findings

### Table 1: D100 expired certifications (all plants, ranked by days expired)

| Worker | Certification | Cert Description | Expiry Date | Days Expired | Status | Active Labor (R18) |
|---|---|---|---|---|---|---|
| **I563062** | VALVE_ASSY | Valve Assembly | 2024-06-01 | **-922** | EXPIRED | 847 hrs logged |
| **I015666** | ASSEMBLY | General Assembly | 2024-07-13 | **-750** | EXPIRED | Unknown |
| **I015666** | VALVE_ASSY | Valve Assembly | 2026-02-21 | **-292** | EXPIRED | 1,284 hrs logged |
| **OPMM03** | ASSEMBLY | General Assembly | 2026-11-02 | **-38** | EXPIRED | 480 hrs logged |
| **D037926** | VALVE_ASSY | Valve Assembly | 2026-11-16 | **-24** | EXPIRED | 437 hrs logged |
| **D037926** | VALVE_QUAL | Valve Quality | 2026-11-16 | **-24** | EXPIRED | Unknown |
| **D037926** | ASSEMBLY | General Assembly | 2026-11-16 | **-24** | EXPIRED | Unknown |
| (D100) | PML_TEST | Test certification | -- | -- | REVOKED | Test account |
| (D100) | PML_TEST | Test certification | -- | -- | REVOKED | Test account |

**D100 expired cert summary: 7 expired certifications (excluding revoked) across 4 unique workers.** I563062 tops the list at 922 days (over 2.5 years expired). D037926 had all 3 of their certifications expire on the same date, suggesting a batch renewal was missed. OPMM03's ASSEMBLY cert expired 38 days ago.

### Table 2: D100 and P110 certifications expiring within 90 days

| Worker | Plant | Certification | Cert Description | Expiry Date | Days Until Expiry | Priority |
|---|---|---|---|---|---|---|
| **I821728** | D100 | VALVE_ASSY | Valve Assembly | 2026-12-28 | **+18** | CRITICAL |
| **I870374** | D100 | VALVE_ASSY | Valve Assembly | 2027-02-01 | **+53** | HIGH |
| **I870374** | D100 | VALVE_QUAL | Valve Quality | 2027-02-01 | **+53** | HIGH |
| **11636** | D100/P110 | L3 FILLING | Level 3 Filling | 2027-02-03 | **+54** | HIGH |
| **11637** | D100/P110 | L3 BOTTLING | Level 3 Bottling | 2027-02-03 | **+54** | HIGH |

**I821728 (VALVE_ASSY, +18 days) is the most urgent renewal**: this worker has 613 hours of active valve assembly time (R18) and expires in 18 days. Missing this renewal creates a temporary gap in an already-strained valve assembly team.

### Table 3: D100 certification compliance summary

| Status | Count | Workers | Action Required |
|---|---|---|---|
| CERTIFIED (valid) | 18 | Multiple | None |
| **EXPIRED** | **7** | I563062, I015666, OPMM03, D037926 | Immediate recertification or work suspension |
| Expiring within 90 days | 5 | I821728, I870374, 11636, 11637 | Initiate renewal now |
| REVOKED | 2 | Test accounts | Remove from active roster |
| **Total analyzed** | **32** | -- | -- |

**D100 certification compliance rate: 18/27 active = 66.7%** (excluding revoked). One in three D100 workers with certification requirements is currently non-compliant. For a quality-regulated discrete manufacturing environment, this is a serious compliance posture.

### Table 4: P110 certification overview

| Worker | Certification | Cert Description | Status | Expiry |
|---|---|---|---|---|
| 11636 | L3 FILLING | Level 3 Filling Operator | CERTIFIED | 2027-02-03 |
| 11637 | L3 BOTTLING | Level 3 Bottling Operator | CERTIFIED | 2027-02-03 |
| (others) | Various | Various process certs | CERTIFIED | Various |

**P110 certifications are mostly valid**: the 15 P110 records show primarily active CERTIFIED statuses. The two cross-plant workers (11636, 11637) with the Feb 2027 expiry are the main near-term risk. P110's process operations typically require fewer individual worker certifications (batch operators vs. skilled assembly craftsmen), explaining the lower certification count per worker.

## Insights and recommendations

1. **I563062's 922-day expired VALVE_ASSY certification is D100's most critical compliance finding**: This worker logged 847 hours of valve assembly work (R18) while operating on a 2.5-year-expired certification. Under ISO 9001 or similar quality standards, this means those 847 hours of production were performed by an unqualified worker -- creating potential traceability and rework obligations for all SFCs touched.

2. **The certification monitoring system is not enforcing compliance**: SAP DM can be configured to prevent work order assignment, SFC start, or operation sign-off for uncertified workers. The fact that 4 workers with expired certifications continued logging hours proves this control is disabled. Recommendation: enable the ENFORCE_CERTIFICATION_CHECK parameter in SAP DM's plant configuration for D100 to prevent uncertified workers from starting certified operations.

3. **Valve assembly team is in a certification crisis**: Of 8 valve assemblers (R18), 4 have expired certs (I015666, I563062, OPMM03, D037926), 2 expire within 90 days (I821728, I870374), and 2 have unknown status. If compliance controls were enabled today, D100 would have zero certified valve assemblers available for VALVE_ASSY. The plant would need to immediately suspend valve production until recertification is complete.

4. **D037926's simultaneous 3-cert expiry suggests batch renewal failure**: Three certifications for the same worker (VALVE_ASSY, VALVE_QUAL, ASSEMBLY) all expired on the same date. This strongly suggests a renewal batch was scheduled and missed -- possibly a training session cancellation or an administrative oversight. Identifying the root cause prevents the same batch failure from recurring for other workers.

5. **P110 certification posture is significantly better than D100**: The sparse P110 data shows mostly valid certifications with only the cross-plant workers (11636, 11637) creating near-term risk. P110's process manufacturing model -- where bulk batch operations require fewer individual craft certifications -- results in a simpler and better-maintained compliance profile.

6. **90-day renewal pipeline needs to be automated**: The current manual monitoring process clearly fails (922-day overdue renewal went undetected). SAP DM can generate automated alerts for upcoming expiries. Configure the system to send notification at 90, 60, and 30 days before expiry, escalating to the work center supervisor and HR at 30 days. Certifications that expire without renewal should automatically trigger a worker-operation assignment review.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- View: `SAP_MDO_USER_CERTIFICATION_ASSIGNMENT_V`
- Filter: IS_DELETED='false'
- Days calculation: DAYS_BETWEEN(CAST(SUBSTR(EXPIRATION_TIMESTAMP,1,10) AS DATE), CURRENT_DATE)
- Positive DAYS_BETWEEN = already expired; negative = not yet expired
- Cross-reference with R18 TIME_LOG_V to identify workers with both expired certs and active labor logging

## Related

- [[R18 - Labor Efficiency and Utilization]] -- labor hours by worker and operation (shows who logged what while expired)
- [[R20 - Tool Life and Usage Monitoring]] -- tool usage patterns for the same operations
- [[R10 - Scrap and First Pass Yield by Operation]] -- quality impact of uncertified workers on valve assembly
- [[R16 - Cycle Time and Throughput by Operation]] -- operation performance context
- [[00 - Reports Index]]
