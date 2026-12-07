# Vendor Security Questionnaire: Lumenfield Analytics (fictional)

> Fictional vendor and fictional answers, written for a portfolio exercise. Assessor: Adam Alme. Review date: December 2026.

**How to read this:** the vendor's answers are self-reported. I rate each one **Meets**, **Partially meets** or **Gap** against Nimbus SaaS Co.'s requirements, and I only call an answer *Meets* when the SOC 2 report or another document supports it. Items marked with a finding ID are explained in the [README](README.md).

## 1. Governance

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 1 | Do you hold an independent security attestation? | SOC 2 Type II, Security and Availability, period Jan 1 to Jun 30, 2026 | Current SOC 2 Type II or ISO 27001 | **Meets** (see TPR-03 and TPR-04 for gaps in coverage) |
| 2 | Do you have a documented information security policy that is reviewed yearly? | Yes, approved by the CTO, last reviewed March 2026 | Reviewed at least annually | **Meets** |
| 3 | Is there a named person responsible for security? | Yes, a Head of Security who reports to the CTO | Named security owner | **Meets** |

## 2. Access control and identity

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 4 | Does the product support SSO for customer users? | Yes, SAML 2.0 | SSO required | **Meets** |
| 5 | Is MFA required for your staff who can reach customer data? | Yes, for all staff and for production access | MFA for all privileged access | **Meets** |
| 6 | Does the product support role-based access for customer users? | Yes, Admin, Analyst and Viewer roles | Role-based access | **Meets** |
| 7 | How fast is access removed when a staff member leaves? | Within 24 hours of termination | 24 hours or less | **Partially meets**: the SOC 2 report found 3 of 25 leavers kept access 5 to 14 days (TPR-01) |
| 8 | Are staff access rights reviewed? | Quarterly access reviews | Quarterly or better | **Meets** |

## 3. Data protection

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 9 | How is customer data encrypted at rest? | AES-256 using AWS KMS | Strong encryption at rest | **Meets** |
| 10 | How is data encrypted in transit? | TLS 1.2 or higher on all connections | TLS 1.2 or higher | **Meets** |
| 11 | Can the customer manage its own encryption keys? | No, keys are managed by the vendor | Preferred, not required | **Partially meets** (TPR-07, Low) |
| 12 | How long is customer data kept after the contract ends, and how is it deleted? | Deleted within 60 days, with a deletion certificate on request | 30 days | **Partially meets**: closed by a contract clause (see README conditions) |

## 4. Cloud and infrastructure

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 13 | Where is customer data stored? | AWS US regions only | US only | **Meets** |
| 14 | Are production and development environments separated? | Yes, separate AWS accounts and networks | Separate environments | **Meets** |
| 15 | Is cloud configuration monitored for drift and misconfiguration? | Yes, automated checks against CIS AWS Foundations benchmarks, alerts to the security team | Continuous monitoring | **Meets** |

## 5. Vulnerability management and testing

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 16 | How often do you scan for vulnerabilities, and what are your fix times? | Weekly authenticated scans; high severity fixed within 30 days | High severity fixed within 30 days | **Partially meets**: 2 of 15 sampled high findings missed the SLA (TPR-02) |
| 17 | Is there an independent penetration test each year? | Yes, most recent in April 2026, summary available under NDA | Annual external test | **Meets** (summary requested, not yet received) |

## 6. Incident response and continuity

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 18 | Do you have a tested incident response plan? | Yes, tabletop exercise held in 2026 | Tested at least yearly | **Meets** |
| 19 | How quickly do you notify customers of an incident that affects their data? | Within 72 hours of confirmation | Within 48 hours | **Partially meets** (TPR-05) |
| 20 | What are your recovery objectives and are backups tested? | RTO 8 hours, RPO 1 hour; restore test run every quarter | RTO 12 hours or better | **Meets** |

## 7. Privacy and subprocessors

| # | Question | Vendor answer | Nimbus requirement | Rating |
|---|---|---|---|---|
| 21 | Do you list your subprocessors and notify customers of changes? | Yes, public list, 30 days notice of changes | List and advance notice | **Meets** |
| 22 | How do you support data subject requests under CCPA and GDPR? | Deletion and export through an admin tool or support ticket within 30 days | Support requests within statutory time limits | **Meets** |

## Result

| Rating | Count |
|---|---|
| Meets | 17 |
| Partially meets | 5 (questions 7, 11, 12, 16, 19) |
| Gap | 0 |

No question was a flat gap, but the SOC 2 report contradicted or weakened three of the vendor's own answers (questions 1, 7 and 16). That is why the SOC 2 review matters: a questionnaire shows what a vendor claims, and the audit report shows what it can prove.
