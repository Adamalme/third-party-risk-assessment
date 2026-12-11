<img width="1568" height="523" alt="image" src="https://github.com/user-attachments/assets/45c26781-ca1f-4578-9f16-65bb6f7ac75c" />

--------------------------------------------------------------------------------------------------------------------------------------------

# Third-Party Risk Assessment: Lumenfield Analytics (fictional vendor)

> **This is a learning and portfolio project. Lumenfield Analytics, Example Assurance LLP, the SOC 2 report, the questionnaire answers and every finding are fictional. Nothing here describes a real company.**

I act as the security assessor for **Nimbus SaaS Co.**, the same fictional company used in my [GRC risk register](https://github.com/Adamalme/grc-risk-register). Nimbus wants to onboard a SaaS product-analytics vendor. I tier the vendor, review its security questionnaire and SOC 2 Type II report, rate the findings, and recommend whether to approve it.
## Summary

| Item | Detail |
|---|---|
| Vendor | Lumenfield Analytics, Inc. (fictional) |
| Service | SaaS product analytics, connected to Nimbus by API and SSO |
| Data shared | Customer email addresses, account IDs, product usage events |
| Hosting | AWS (US regions), shared responsibility model |
| Vendor tier | **Tier 1 (high)**: handles customer personal data and is integrated into production |
| Inherent risk | **16 High** (likelihood 4 x impact 4) |
| Residual risk (with conditions) | **8 Medium** |
| Recommendation | **Approve with conditions**, reassess in 12 months |

## How I did it

1. **Tier the vendor** by data sensitivity, integration depth and business criticality.
2. **Send a security questionnaire** and score each answer as Meets, Partially meets or Gap. See [vendor-security-questionnaire.md](vendor-security-questionnaire.md).
3. **Review the SOC 2 Type II report**: opinion, scope, exceptions, subservice organizations and the controls Nimbus must run itself. See [soc2-report-review.md](soc2-report-review.md).
4. **Compare the two sources** and look for answers the report does not support.
5. **Rate each finding** on a 5 x 5 likelihood and impact scale.
6. **Recommend a decision** with conditions and a reassessment date.

## Risk scale

Score = likelihood (1 to 5) x impact (1 to 5).

| Score | Rating |
|---|---|
| 1 to 4 | Low |
| 5 to 11 | Medium |
| 12 to 19 | High |
| 20 to 25 | Critical |

## Findings

| ID | Finding | Source | L | I | Score | Rating |
|---|---|---|---|---|---|---|
| TPR-01 | 3 of 25 sampled leavers kept access 5 to 14 days after termination; the policy says 24 hours (SOC 2 exception, CC6.2) | SOC 2 | 3 | 4 | 12 | **High** |
| TPR-02 | 2 of 15 sampled high-severity vulnerabilities were fixed after the 30-day SLA (SOC 2 exception, CC7.1) | SOC 2 | 3 | 3 | 9 | Medium |
| TPR-03 | The report ends June 30, 2026. No bridge letter covers July 1 to today | SOC 2 | 3 | 3 | 9 | Medium |
| TPR-04 | The Confidentiality criterion is not in scope, although the vendor stores customer personal data | SOC 2 | 3 | 3 | 9 | Medium |
| TPR-05 | The vendor commits to incident notice in 72 hours; Nimbus policy requires 48 hours | Questionnaire | 2 | 4 | 8 | Medium |
| TPR-06 | A carved-out support-ticketing subservice provider has no documented review by the vendor | SOC 2 | 2 | 3 | 6 | Medium |
| TPR-07 | No customer-managed encryption keys; the vendor holds the keys | Questionnaire | 1 | 4 | 4 | Low |

## Recommendation and conditions

**Approve with conditions.** Nimbus can onboard Lumenfield once these are done:

1. **Bridge letter.** The vendor provides a letter dated within the last 90 days confirming no material control changes since June 30, 2026 (TPR-03).
2. **Access removal evidence.** The vendor gives written evidence of the fix for late access removal, such as automated deprovisioning tied to HR termination, plus one clean quarter of results (TPR-01).
3. **Contract terms.** Add a 48-hour incident notification clause (TPR-05), a 30-day SLA for high vulnerabilities (TPR-02), annual delivery of the SOC 2 report, and deletion of Nimbus data within 30 days of termination.
4. **Data minimization.** Send pseudonymous account IDs instead of raw email addresses where the analytics do not need them. This lowers the impact of every finding above.
5. **Confidentiality coverage.** Ask for the Confidentiality criterion in the next SOC 2 report, or accept the gap in writing with a named owner (TPR-04).

Nimbus keeps its own responsibilities: reviewing user lists quarterly, enforcing SSO, and removing departed staff from the tool (see the user-entity controls in the SOC 2 review).

## Control mapping

| Framework | Reference |
|---|---|
| NIST SP 800-53 Rev. 5 | SA-9 External System Services, SR-3 Supply Chain Controls and Processes, SR-6 Supplier Assessments and Reviews, AC-2 Account Management, RA-5 Vulnerability Monitoring and Scanning, IR-6 Incident Reporting |
| SOC 2 (Trust Services Criteria) | CC9.2 vendor and business partner risk, CC6.2 and CC6.3 access, CC7.1 vulnerability management |
| ISO/IEC 27001:2022 | A.5.19 to A.5.22 supplier relationships, A.8.8 technical vulnerabilities |

## Limits of this project

- Everything is fictional. I tested nothing; a real assessment would also verify evidence such as screenshots, configuration exports and penetration test summaries.
- Questionnaire answers are self-reported by the vendor. I only treat an answer as met when the SOC 2 report supports it.
- The scale is my own simple 5 x 5 model, not a standard.

## Files

| File | What it is |
|---|---|
| [vendor-security-questionnaire.md](vendor-security-questionnaire.md) | 22 questions, fictional vendor answers, and my rating of each |
| [soc2-report-review.md](soc2-report-review.md) | Review of the fictional SOC 2 Type II report |
