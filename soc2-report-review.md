# SOC 2 Type II Report Review: Lumenfield Analytics (fictional)

> The report summary below is fictional and was written for this portfolio exercise. Auditor "Example Assurance LLP" does not exist. Reviewer: Adam Alme. Review date: December 2026.

## 1. Report facts

| Item | Detail |
|---|---|
| Report type | SOC 2 Type II |
| Service auditor | Example Assurance LLP (fictional) |
| Period covered | January 1, 2026 to June 30, 2026 (6 months) |
| Criteria in scope | Security (common criteria) and Availability |
| Criteria not in scope | Confidentiality, Processing Integrity, Privacy |
| System described | Lumenfield analytics platform: web app, ingestion API, data warehouse on AWS |
| Auditor opinion | Unqualified (clean), with exceptions noted in 2 controls |

## 2. What I checked first

| Check | Result |
|---|---|
| Is it a Type II (operating effectiveness over time), not only a Type I? | Yes |
| Is the period long enough? | 6 months is acceptable; 12 months is stronger |
| Is the report recent? | Period ended 5 months ago, so a bridge letter is needed (TPR-03) |
| Does the system description cover the service Nimbus will use? | Yes, including the ingestion API |
| Do the criteria cover what Nimbus cares about? | Security and Availability yes; **Confidentiality no** (TPR-04) |
| Is the opinion qualified? | No |

## 3. Exceptions noted by the auditor

| Control | Test | Result | Vendor response (as reported) | My assessment |
|---|---|---|---|---|
| CC6.2: access is removed when staff leave | Sample of 25 leavers | **3 exceptions**: access removed 5, 9 and 14 days after termination, not within 24 hours | Manual ticket step was missed; automation planned for Q3 2026 | Real risk. The access was to production systems that hold customer data. Needs proof that automation is live (TPR-01) |
| CC7.1: high-severity vulnerabilities fixed in 30 days | Sample of 15 high findings | **2 exceptions**: fixed at day 41 and day 52 | Patches delayed by a release freeze; exceptions now need risk approval | Moderate. Process fix is reasonable, but I want the SLA in the contract (TPR-02) |

Everything else the auditor sampled passed. A clean opinion with two small exceptions is common, and the exceptions themselves tell me more than the opinion does.

## 4. Subservice organizations

| Provider | Role | Treatment in report | Review |
|---|---|---|---|
| Amazon Web Services | Cloud hosting | Carve-out: AWS controls are excluded and relied on through AWS's own report | Acceptable and expected. I would still confirm the vendor reviews AWS's report yearly |
| Support ticketing provider (fictional) | Customer support tool that can hold customer email addresses | Carve-out with no evidence that the vendor reviews it | **Gap** (TPR-06): customer data reaches a provider nobody appears to oversee |

## 5. Complementary user-entity controls (what Nimbus must do)

The vendor's controls only work if the customer does its part. Nimbus accepts these duties when it onboards:

| User-entity control | Owner at Nimbus | Evidence to keep |
|---|---|---|
| Enforce SSO for all Lumenfield users and disable local passwords | IT / Security | SSO configuration screenshot |
| Review the list of Lumenfield users every quarter | Security | Signed review record |
| Remove departed staff from Lumenfield through the offboarding process | IT / HR | Offboarding ticket |
| Send only the data fields that are necessary | Data owner | Data flow description |
| Report suspected incidents to the vendor promptly | Security | Incident ticket |

## 6. Questionnaire versus report

| Topic | Vendor questionnaire said | SOC 2 report showed |
|---|---|---|
| Access removal | Within 24 hours | 3 of 25 leavers missed this |
| Vulnerability fix times | High severity in 30 days | 2 of 15 missed this |
| Confidentiality | Customer data is protected | Confidentiality criterion not audited |

## 7. Conclusion

The vendor has a real control environment and an honest, mostly clean report. The main concerns are **late access removal**, **late vulnerability fixes**, **no coverage after June 30**, and **no audited confidentiality controls** for personal data. None blocks onboarding on its own, so the recommendation is to **approve with conditions**, listed in the [README](README.md). I would reassess in 12 months using the next SOC 2 report and check that both exceptions are closed.

## 8. Notes for a real review

- Read the whole report, not just the auditor's opinion. The opinion is one page; the useful detail is in the control tests and exceptions.
- Always read the subservice, exception and user-entity control sections.
- Ask for the bridge letter, penetration test summary and a list of subprocessors at the same time as the report.
