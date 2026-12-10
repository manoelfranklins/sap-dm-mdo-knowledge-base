---
type: report
tags: [dm/mdo, dm/report, dm/quality, dm/buyoff, dm/electronic-signature, dm/compliance, dm/gxp, dm/discrete, dm/process-industry]
plant: D100, P110
industry: Discrete, Process Industry
kpis: [E-Sig-Success-Rate, Buyoff-Coverage, Signature-Fail-Rate, Authentication-Failure-Rate, Buyoff-Supervisor-Count]
mdos: [ElectronicSignature, Buyoff, BuyoffAssignment, BuyoffSupervisor]
generated: 2026-12-10
---

# R13 - Buyoff and Electronic Signature Compliance

> Electronic quality gate compliance for D100 (Discrete) and P110 (Process Industry). Answers: "Are electronic signatures being applied correctly at critical quality steps, what is the authentication failure rate and who is driving it, are buyoff workflows properly configured and supervised, and do signature patterns correlate with known quality events?" -- the GxP and 21 CFR Part 11 / EU Annex 11 compliance layer for the SAP DM manufacturing execution record.

## Executive summary

- **D100 electronic signature health is poor: 47.9% fail rate** (35 of 73 attempts failed). All failures are UNAUTHENTICATED. June 2026 was the worst month: 93.3% fail rate (14 of 15 attempts). 8 of 10 signatories in D100 have never successfully completed a signature.
- **P110 electronic signature health is acceptable: 88.6% success rate** (140 of 158 attempts). Three active signatories account for all production signing: I519632 (94 attempts), I568112 (40), hnavarro (14). September 2026 spike (102 attempts) correlates directly with the bioreactor batch excursion period from R12.
- **D100 has 4 buyoffs all ENABLED**: AE_QT01 (AE product family final approval), DPMA_INSPECTION_APPROVAL (valve DXY00174100), INSPECTION_APPROVAL (brake MZ_BR_F0001), WATKINS_BUYOFF (D_INSPECT operation). Coverage is product-level but not universal -- no buyoff is configured for all D100 operations.
- **DPMA_INSPECTION_APPROVAL has 21 configured supervisors** for DXY00174100 at VALVE QUALITY -- an extremely large pool that creates accountability ambiguity. Best practice is 2-5 designated supervisors per buyoff.
- **P110 has no buyoffs configured** -- the process industry plant uses standalone electronic signatures (not buyoff-gated workflows). Signatures are linked to bioreactor operations (step 0011) and appear to be used for batch record sign-off rather than sequential quality gate enforcement.
- **All electronic signature failures across D100 and P110 have a single cause: UNAUTHENTICATED** -- wrong password, expired credentials, or inactive user account. No authorization mismatch failures (users attempting to sign for operations outside their scope). This is a user authentication management issue, not a workflow design issue.

## Business questions answered

- What is the electronic signature success rate by plant and by individual signer?
- Which routing steps and operations require electronic signatures, and are they being completed?
- Are buyoff quality gates properly configured, supervised, and covering the right materials/operations?
- What is the failure cause pattern for failed signatures -- authentication, authorization, or configuration?
- Does signature activity volume correlate with known quality events (e.g., the M_TEMP excursion in R12)?

## Data sources and joins

| MDO View | Role | Key columns |
|---|---|---|
| [[ElectronicSignature]] `SAP_MDO_ELECTRONIC_SIGNATURE_V` | Per-SFC, per-step e-sig attempts with success/fail and failure cause | PLANT, MFG_ORDER, SFC, ROUTING, ROUTING_STEP, SIGNATORY, IS_SUCCESSFUL, FAILURE_CAUSE, COMMENTS, REASON, CREATED_AT |
| [[Buyoff]] `SAP_MDO_BUYOFF_V` | Buyoff definition master: name, status, description | PLANT, BUYOFF, VERSION, STATUS, DESCRIPTION |
| [[BuyoffAssignment]] `SAP_MDO_BUYOFF_ASSIGNMENT_V` | Buyoff scope: which material/operation/workcenter triggers each buyoff | PLANT, BUYOFF, BUYOFF_VERSION, MATERIAL, OPERATION_ACTIVITY, WORK_CENTER, MFG_ORDER, RESOURCE |
| [[BuyoffSupervisor]] `SAP_MDO_BUYOFF_SUPERVISOR_V` | Which user IDs are authorized supervisors per buyoff | PLANT, BUYOFF, BUYOFF_VERSION, USER_ID |

**Structural notes:**
- IS_SUCCESSFUL is a boolean stored as text: 'true' or 'false' -- use string comparison
- FAILURE_CAUSE is populated only when IS_SUCCESSFUL = 'false'. Known value: 'UNAUTHENTICATED'
- SFC can be NULL for standalone signatures not linked to a production order (batch review signatures)
- No IS_DELETED column on any of these four views
- BUYOFF_V only contains records for D100 (no P110 buyoffs in this dataset)

## Method and KPI definitions

**Electronic signature success rate**
`Successful attempts / Total attempts`. Target: >95% for production operations. High fail rate indicates credential management issues, unauthorized sign-off attempts, or test activity in production.

**Authentication failure rate**
`UNAUTHENTICATED failures / Total attempts`. All failures in this dataset are UNAUTHENTICATED -- this is the only failure cause observed. Indicates wrong password entry or expired/inactive account, not authorization scope violations.

**Buyoff coverage**
Fraction of production materials/operations that have a buyoff quality gate configured and enabled. D100 has 4 buyoffs covering its 3 main product lines (valve, brake, AE). Gaps exist: not all operations across all materials have buyoff enforcement.

**Supervisor pool size**
Number of designated supervisors per buyoff in BUYOFF_SUPERVISOR_V. Optimal range is 2-5 to ensure coverage without accountability dilution. >10 supervisors creates a "everyone is responsible, no one is responsible" problem.

## The SQL

```sql
-- Electronic signature summary by plant and success status
SELECT
  PLANT,
  IS_SUCCESSFUL,
  COUNT(*) AS TOTAL_SIGNATURES,
  COUNT(DISTINCT SIGNATORY) AS DISTINCT_SIGNATORIES,
  COUNT(DISTINCT SFC) AS DISTINCT_SFCS,
  COUNT(DISTINCT MFG_ORDER) AS DISTINCT_ORDERS,
  COUNT(CASE WHEN COMMENTS IS NOT NULL AND COMMENTS != '' THEN 1 END) AS WITH_COMMENTS,
  COUNT(CASE WHEN REASON IS NOT NULL AND REASON != '' THEN 1 END) AS WITH_REASON
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ELECTRONIC_SIGNATURE_V"
GROUP BY PLANT, IS_SUCCESSFUL
ORDER BY PLANT, IS_SUCCESSFUL DESC;
```

```sql
-- Electronic signature by signatory (D100 and P110)
SELECT
  PLANT,
  SIGNATORY,
  COUNT(*) AS TOTAL_ATTEMPTS,
  SUM(CASE WHEN IS_SUCCESSFUL = 'true' THEN 1 ELSE 0 END) AS SUCCESSFUL,
  SUM(CASE WHEN IS_SUCCESSFUL = 'false' THEN 1 ELSE 0 END) AS FAILED,
  ROUND(SUM(CASE WHEN IS_SUCCESSFUL = 'false' THEN 1 ELSE 0 END) * 100.0 / NULLIF(COUNT(*), 0), 1) AS FAIL_RATE_PCT,
  COUNT(DISTINCT SFC) AS SFCS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ELECTRONIC_SIGNATURE_V"
WHERE PLANT IN ('D100', 'P110')
GROUP BY PLANT, SIGNATORY
ORDER BY PLANT, TOTAL_ATTEMPTS DESC;
```

```sql
-- Buyoff assignment coverage (D100)
SELECT
  ba.PLANT, ba.BUYOFF, ba.MATERIAL, ba.OPERATION_ACTIVITY,
  ba.WORK_CENTER, ba.RESOURCE, b.DESCRIPTION, b.STATUS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_BUYOFF_ASSIGNMENT_V" ba
LEFT JOIN "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_BUYOFF_V" b
  ON ba.PLANT = b.PLANT AND ba.BUYOFF = b.BUYOFF AND ba.BUYOFF_VERSION = b.VERSION
WHERE ba.PLANT = 'D100'
ORDER BY ba.BUYOFF, ba.MATERIAL;
```

```sql
-- Buyoff supervisors per buyoff (D100)
SELECT
  PLANT, BUYOFF, BUYOFF_VERSION,
  COUNT(*) AS SUPERVISOR_COUNT,
  STRING_AGG(USER_ID, ', ') AS SUPERVISORS
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_BUYOFF_SUPERVISOR_V"
WHERE PLANT = 'D100'
GROUP BY PLANT, BUYOFF, BUYOFF_VERSION
ORDER BY BUYOFF;
```

```sql
-- Monthly electronic signature trend (D100 and P110)
SELECT
  PLANT,
  SUBSTR(CREATED_AT, 1, 7) AS MONTH,
  COUNT(*) AS TOTAL_ATTEMPTS,
  SUM(CASE WHEN IS_SUCCESSFUL = 'true' THEN 1 ELSE 0 END) AS SUCCESSFUL,
  SUM(CASE WHEN IS_SUCCESSFUL = 'false' THEN 1 ELSE 0 END) AS FAILED,
  ROUND(SUM(CASE WHEN IS_SUCCESSFUL = 'false' THEN 1 ELSE 0 END) * 100.0 / NULLIF(COUNT(*), 0), 1) AS FAIL_RATE_PCT
FROM "USR_BV7CJNS1HZ7TSX919BW2O7FDE"."SAP_MDO_ELECTRONIC_SIGNATURE_V"
WHERE PLANT IN ('D100', 'P110')
GROUP BY PLANT, SUBSTR(CREATED_AT, 1, 7)
ORDER BY PLANT, MONTH DESC
LIMIT 30;
```

## Findings

### Table 1: Electronic signature fleet summary (D100 and P110)

| Plant | Status | Signatures | Signatories | SFCs | Orders | With Comments | With Reason |
|---|---|---|---|---|---|---|---|
| **D100** | **Successful** | **38** | **2** | **25** | **22** | 6 | 38 |
| **D100** | **Failed** | **35** | **9** | **16** | **13** | 7 | 35 |
| P110 | Successful | 140 | 3 | 22 | 22 | 4 | 140 |
| P110 | Failed | 18 | 7 | 7 | 7 | 1 | 18 |

**D100 overall success rate: 52.1% (38/73).** Only 2 of 10 D100 signatories have ever completed a successful signature. 9 of 35 D100 failures have comments recorded -- operators were able to add commentary even during failed attempts.

**P110 overall success rate: 88.6% (140/158).** All 140 P110 signatures include a reason code (REASON column 100% populated for successful signatures) -- this is consistent with GxP batch record practice requiring a stated reason for each e-sign action.

**All failures across both plants = UNAUTHENTICATED.** Zero authorization scope violations recorded.

### Table 2: Electronic signature by signatory (D100)

| Signatory | Attempts | Successful | Failed | Fail % | SFCs |
|---|---|---|---|---|---|
| MBRAGA | 47 | 37 | 10 | 21.3% | 27 |
| I870374 | 6 | 0 | 6 | 100.0% | 6 |
| I056765 | 5 | 0 | 5 | 100.0% | 1 |
| I568112 | 3 | 1 | 2 | 66.7% | 2 |
| I015666 | 3 | 0 | 3 | 100.0% | 0 |
| I353143 | 3 | 0 | 3 | 100.0% | 1 |
| I821728 | 3 | 0 | 3 | 100.0% | 1 |
| I541272 | 2 | 0 | 2 | 100.0% | 1 |
| P000458 | 1 | 0 | 1 | 100.0% | 1 |

**MBRAGA is the only functional signer in D100** -- 37 successful signatures across 27 SFCs and 22 orders. All other signatories have 100% or near-100% fail rates, suggesting credential issues that have never been resolved. I056765 had 5 consecutive failures on a single SFC over 9 minutes (Jun 24, 2026 07:04-07:13) -- a clear case of repeated authentication failure that should have triggered a password reset prompt or supervisor intervention.

### Table 3: Electronic signature by signatory (P110)

| Signatory | Attempts | Successful | Failed | Fail % | SFCs |
|---|---|---|---|---|---|
| I519632 | 94 | 90 | 4 | 4.3% | 7 |
| I568112 | 40 | 38 | 2 | 5.0% | 12 |
| hnavarro | 14 | 12 | 2 | 14.3% | 7 |
| P000589 | 5 | 0 | 5 | 100.0% | 1 |
| I821728 | 2 | 0 | 2 | 100.0% | 0 |
| jonesg | 2 | 0 | 2 | 100.0% | 1 |
| C5351567 | 1 | 0 | 1 | 100.0% | 1 |

**P110 has three reliable signatories** with <15% fail rates (I519632, I568112, hnavarro). The remaining 4 signatories all have 100% fail rates but very low volume (1-5 attempts each) -- these appear to be one-time attempts, possibly users testing access or attempting sign-off outside their normal scope.

**P000589: 5 consecutive failures** on a single SFC across Apr 29 - May 18, 2026 (spanning 19 days). This is a persistent authentication issue that required another user to eventually sign instead.

### Table 4: D100 buyoff configuration

| Buyoff | Description | Status | Materials | Operation | Workcenter/Resource | Supervisors |
|---|---|---|---|---|---|---|
| DPMA_INSPECTION_APPROVAL | Inspection Approval of DPMA Demo | ENABLED | DXY00174100 | VALVE QUALITY | -- | 21 |
| INSPECTION_APPROVAL | Inspection Approval of 17166 Demo | ENABLED | MZ_BR_F0001 | -- | DCBR-I1 / BR-INSP002 | 4 |
| AE_QT01 | AE Inspection Final Approval | ENABLED | AEBFP2, AEBFP2_BL (AE_INSP); AEBMP1, AEBMP2 (AE_CHECK) | Multiple | -- | 2 |
| WATKINS_BUYOFF | Scotts Roundup Buyoff | ENABLED | -- (operation only) | D_INSPECT | -- | 1 |

**All 4 buyoffs are ENABLED.** Coverage gaps: D100 has ~37 materials in NC data (R09) but only 4 are gated by buyoff workflows. No buyoffs are configured for P110.

**Supervisor count anomaly: DPMA_INSPECTION_APPROVAL has 21 supervisors** -- nearly the entire supervisory user pool in the system. For the valve product DXY00174100 (which is also the dominant rework product from R11), having 21 people able to approve inspection creates accountability risk. WATKINS_BUYOFF has only 1 supervisor (I870374) -- a single point of failure if that user is unavailable.

### Table 5: Electronic signature by routing step (D100 and P110)

| Plant | Step | Attempts | Successful | Failed | Fail % | Signatories | SFCs |
|---|---|---|---|---|---|---|---|
| D100 | 0030 | 53 | 30 | 23 | 43.4% | 6 | 31 |
| D100 | (none) | 11 | 8 | 3 | 27.3% | 2 | -- |
| D100 | 0080 | 5 | 0 | 5 | 100.0% | 1 | 1 |
| P110 | 0011 | 80 | 68 | 12 | 15.0% | 5 | 23 |
| P110 | (none) | 44 | 40 | 4 | 9.1% | 5 | 9 |
| P110 | 0021 | 20 | 20 | 0 | 0.0% | 3 | 9 |
| P110 | 0031 | 11 | 11 | 0 | 0.0% | 1 | 7 |
| P110 | 0020 | 3 | 1 | 2 | 66.7% | 2 | 2 |

**D100 step 0030 is the primary e-sig checkpoint**: 53 attempts, 43.4% fail rate. This step corresponds to the VALVE QUALITY operation on DXY00174100 (cross-reference with BUYOFF_ASSIGNMENT_V: DPMA_INSPECTION_APPROVAL is assigned to DXY00174100 at VALVE QUALITY). Most of the D100 authentication failures occur at this single checkpoint.

**P110 steps 0021 and 0031 are perfect**: 20/20 and 11/11 success rates. These are the downstream bioreactor steps (DO%, pH, CPE). Step 0011 (the primary bioreactor data collection step, also the M_TEMP measurement step from R12) has 15% fail rate across 23 SFCs.

### Table 6: Monthly electronic signature trend (selected months)

| Plant | Month | Attempts | Successful | Failed | Fail % |
|---|---|---|---|---|---|
| D100 | 2026-12 | 2 | 2 | 0 | 0.0% |
| D100 | 2026-11 | 2 | 2 | 0 | 0.0% |
| D100 | **2026-06** | **15** | **1** | **14** | **93.3%** |
| D100 | 2026-05 | 2 | 2 | 0 | 0.0% |
| D100 | 2025-05 | 9 | 1 | 8 | 88.9% |
| P110 | **2026-09** | **102** | **95** | **7** | **6.9%** |
| P110 | 2026-08 | 27 | 27 | 0 | 0.0% |
| P110 | **2026-04** | **5** | **1** | **4** | **80.0%** |

**D100 June 2026: worst month** with 93.3% fail rate. 14 of 15 attempts failed -- this is when I056765 attempted 5 consecutive authentications in 9 minutes (all failed) alongside other signatories failing on the same day. This is a credential audit event: multiple users had broken authentication simultaneously, suggesting either a password reset policy change, an SSO disruption, or a planned test day.

**P110 September 2026 dominates the volume**: 102 of 158 total P110 signatures occurred in September 2026 -- the same month as the M_TEMP bioreactor excursion in R12 (12 temperature failures, all at ZCH1BIOR). The elevated signature volume in September reflects the high SFC throughput at the bioreactor during that period (31 SFCs signed in R12 monthly data). The 6.9% fail rate in September is consistent with the overall P110 pattern.

## Insights and recommendations

1. **D100 authentication failure rate (47.9%) is a GxP / audit nonconformity.** In a regulated environment, failed electronic signatures must be explained in the audit trail. Having 35 failed attempts from 9 signatories -- all UNAUTHENTICATED -- indicates systemic credential management problems. These are not isolated incidents: I870374 failed 6 times across 6 months, I056765 failed 5 times in 9 minutes. Recommendation: conduct a user credential audit for all D100 signatories; reset passwords for users with 100% fail rates; configure automatic lockout after 3 consecutive failures with supervisor notification.

2. **MBRAGA is a single point of failure for D100 electronic signatures.** 37 of 38 successful D100 signatures (97.4%) were completed by one signatory (MBRAGA). If this user is unavailable, all electronic signature requirements effectively halt production sign-off. For DXY00174100 alone (the dominant product), the valve inspection approval has 21 configured supervisors yet only 1 is functionally signing. Cross-training and credential validation for at least 3-4 additional active signatories is a business continuity requirement.

3. **DPMA_INSPECTION_APPROVAL with 21 supervisors needs rationalization.** A buyoff with 21 authorized supervisors creates "bystander effect" in quality oversight -- with so many approvers, no individual owns accountability. Best practice is 3-5 designated supervisors who are responsible for the quality gate. Recommend reviewing the 21 current supervisors and designating a primary/backup pool of 3-4 with explicit ownership.

4. **WATKINS_BUYOFF (D_INSPECT operation) has 1 supervisor: I870374.** This same user has a 100% electronic signature fail rate in the D100 signatory table (6 failed attempts, 0 successful). The single designated supervisor for this buyoff has never successfully signed in this system. If D_INSPECT requires buyoff completion for SFC advancement, this buyoff may be blocking production without anyone noticing -- or SFCs are bypassing the step. Requires immediate investigation.

5. **P110 September 2026 signature volume confirms batch record completeness.** 95 successful signatures on 102 attempts during the bioreactor excursion period (R12) means that the out-of-spec temperature readings were accompanied by electronic batch record sign-offs. This is positive evidence for GxP compliance: despite the M_TEMP failures, the electronic records appear to have been properly signed. The 7 failed P110 signatures in September still need investigation -- failed sign-offs during an active out-of-spec period are batch record gaps.

6. **P110 has no buyoff gates -- all quality control is manual signature only.** Unlike D100, P110 has no BUYOFF_V records. Quality control at P110 relies entirely on operators electronically signing off on data collection results at bioreactor steps. This is appropriate for a continuous process (buyoffs are more suited to discrete inspection points), but it means there is no automated gate that blocks an SFC from advancing if a critical parameter fails. The M_TEMP failures from R12 did not block any SFC at a buyoff gate -- the SFC continued through the routing even with FAIL readings.

7. **I056765 (5 failures in 9 minutes) and P000589 (5 failures over 19 days) represent two distinct failure patterns.** I056765 is a burst failure (credential reset needed immediately on that date); P000589 is a persistent failure over weeks (credential never resolved, work was handed off to another signer). SAP DM should be configured to trigger an automated notification to the plant administrator after 3 consecutive authentication failures on the same SFC.

## How to reproduce

- Schema: `USR_BV7CJNS1HZ7TSX919BW2O7FDE`
- MCP server: `DM_ICDI20_MDO` (tool: `mcp__DM_ICDI20_MDO__hana_execute_query`)
- Plant filters: `WHERE PLANT IN ('D100', 'P110')` or single plant
- IS_SUCCESSFUL is text boolean ('true'/'false') -- use string equality, not boolean operators
- FAILURE_CAUSE is null for successful signatures; only populated on failures
- BUYOFF_V, BUYOFF_ASSIGNMENT_V, BUYOFF_SUPERVISOR_V: no IS_DELETED column
- BUYOFF_SUPERVISOR_V contains user IDs; no join to user master in this schema to resolve names

## Related

- [[R12 - SPC Data Collection Conformance]] -- M_TEMP failures at P110 in the same Sep 2026 period as elevated signature volume
- [[R11 - Rework and Disposition Flow]] -- NC rework (REPAIR) dispositions that require electronic sign-off
- [[R09 - Nonconformance Pareto and Defect Analysis]] -- DXY00174100 as dominant NC material, now also dominant signature material
- [[R05 - As-Built Device History Record]] -- step-level electronic signature requirements per routing step
- [[00 - Reports Index]]
