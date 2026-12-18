# IAM Access Review | simulated quarterly recertification
Andrea Hudson | Independent GRC Portfolio Project
**Training-only.** All identities, systems, records, decisions and evidence are fictional. No real account was accessed or changed.

## Business problem
Excess permissions, dormant identities and orphaned contractor access can expose sensitive data and undermine separation of duties. The review models an enterprise access recertification across Finance, HR, IT, Operations, Legal and Security.

## Scope and method
- Review date: 2026-10-12; follow-up snapshot: 2026-10-19. Seven sampled entitlements from the six functions; no assertion about the enterprise-wide population or other entitlements.
- Review every sampled entitlement against current role, business need, privilege, employment status and last-login date.
- Scenario policy: quarterly recertification of in-scope entitlements, 90 calendar days of inactivity triggers review and removal unless an approved, time-limited exception exists. A departed contractor's access requires prompt removal; mock SLA is one day. Routine removals target seven calendar days. These are **scenario-specific** thresholds, not universal NIST deadlines.
- Manager and system owner approve retain/remove decisions; IAM implements remediation, independent reviewer checks post-change system evidence. A ticket owner claiming completion is not sufficient.
- A retained privilege supported by ordinary role authorization is not an exception. A policy deviation requires documented justification, owner approval, expiry, and safeguards; none demonstrated here. [Exception register](exception-register.csv) is a deliberately empty template.
- Count as closed only when a Remove decision has implementation date, independent verification date and evidence reference.

## Outcomes (as of Oct. 19)
7 assessed, 4 retain, 3 remove; 1 removal verified, 2 unresolved (1 overdue former contractor, 1 pending verification). Thus review decision coverage is 100% of the seven-row sample; closure coverage is 1/3 (33.3%). No evidence-backed exceptions recorded.

This is version 2 of the original Oct. 12 scenario. The synthetic attestation packet and one verified post-remediation packet are **newly constructed illustrations**, not retroactive verification from the original files.

## Deliverables
- [Access review data](access-review.csv), [Exception register](exception-register.csv)
- [Evidence index](evidence/evidence-index.csv) and labeled example packets
- [Audit findings and remediation plan](audit-findings.md)
- [Workbook](iam-access-review.xlsx) and [dashboard](dashboard.png)
- [One-page executive brief](executive-summary.pdf)

## Framework references
[NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final): AC-2 account management, AC-2(3) disabling accounts, AC-6 least privilege, AC-6(7) review of user privileges. [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf): PR.AA-05 permissions lifecycle, review, least privilege and separation of duties. These are illustrative mappings, not a certification or regulatory conclusion.
