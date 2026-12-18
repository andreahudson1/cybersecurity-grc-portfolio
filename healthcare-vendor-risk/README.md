# Healthcare Vendor Risk Assessment
**Independent GRC portfolio project · synthetic data only · assessment date: 2026-10-12**

## Scenario and scope
A fictional healthcare organization reviews a vendor providing a patient portal and messaging service (V001) that processes modeled PHI/PII. This project focuses on renewing its existing contract (modeled end date January 1, 2027) and evaluating any proposed production expansion. Two additional vendors (V002 and V003) receive preliminary screening only. All names, assets, evidence and results are illustrative, not a real employer engagement, certification, audit opinion or regulatory determination. No actual PHI, credentials, system configurations or customer records are included.

## Start here
- [Executive decision brief (PDF)](executive-summary.pdf)
- [Download assessment workbook (XLSX)](healthcare-vendor-risk-workflow.xlsx)
- [Dashboard image](dashboard.png)
- [Detailed assessment and decision](final-assessment-V001.md)
- [Assessment methodology and workbook instructions](workbook-instructions.md)
- [Presentation outline](presentation-slides.md)

![Synthetic assessment dashboard with counts and exposure by vendor](dashboard.png)

## Traceability
| Stage | Artifact |
| --- | --- |
| Vendor intake and scope | [Vendor intake CSV](vendor-intake.csv) |
| Due diligence | [Questionnaire CSV](security-questionnaire.csv) |
| Requirements and controls | [Control mapping CSV](control-mapping.csv) |
| Evidence review | [Evidence index CSV](evidence-index.csv) and [mock evidence folder](evidence/) |
| Risk analysis and mitigation | [Risk register CSV](risk-register.csv) |
| Decision and follow-up | [Final assessment](final-assessment-V001.md) |

The workbook contains dashboard, intake, questionnaire, mapping, register, evidence, and methodology tabs with formulas, filters, conditional formatting and sample cached values. The markdown report, PDF and image are fixed-date outputs from the same dataset; update them if data changes.

## Methodology and references
The analysis uses a defined likelihood × impact matrix and evidence-status model; NIST does not prescribe this exact scoring method. References identify relevant concepts rather than certifying compliance or declaring every control mandatory. HIPAA applicability and legal obligations depend on the facts; privacy/legal review is required.

- [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf)
- [NIST SP 800-53 Rev. 5, security and privacy controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final)
- [NIST SP 800-53A Rev. 5, control assessment](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)
- [NIST SP 800-30 Rev. 1, risk assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-66 Rev. 2, HIPAA resource guide](https://csrc.nist.gov/pubs/sp/800/66/r2/final)
- [HHS HIPAA audit protocol](https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/audit/protocol/index.html)
- [HHS business associate guidance](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/index.html)
- [HHS guidance on cloud-provider documentation and audits](https://www.hhs.gov/hipaa/for-professionals/faq/do-the-hipaa-rules-require-csps/index.html)

Prepared by Andrea Hudson | Independent GRC Portfolio Project.
