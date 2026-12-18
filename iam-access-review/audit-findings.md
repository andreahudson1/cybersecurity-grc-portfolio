# IAM Access Review — executive audit findings
**Prepared by:** Andrea Hudson | Independent GRC Portfolio Project (synthetic)  
**As of:** October 19, 2026. **Initial assessment:** October 12, 2026.

## Evidence-based findings
| Finding | Risk / rationale | Accountable owner | Mitigation and outcome |
|---|---|---|---|
| F-01 U001 redundant Finance admin access | High: transferred role may retain unnecessary privileged rights | Finance system owner | JIRA-1234: verified closed Oct 15 using REV-002 |
| F-02 U003 former contractor | High: inactive contractor could retain privileged access | IT system owner | JIRA-1235: open, overdue since Oct 13. Escalate to IAM lead and verify revocation |
| F-03 U005 dormant payables access | Medium: no recorded activity for 271 days at review; no continuing need | Finance system owner | JIRA-1236: completion claimed Oct 16; obtain independent confirmation before closure |

Reviewed seven sampled records; four retained; three removal decisions; one independently verified removal; two unresolved (one overdue, one due today). Two retained admin entitlements (U002, U007) have mock business justification and owner attestation; these are ordinary approvals, not policy exceptions. No recorded approved exceptions. This sample does not support a claim about 100% of enterprise privileged access.

## Overall recommendation
High priority follow-up for U003. Do not represent recertification as fully remediated. U003 requires immediate escalation, and U005 requires a dated post-removal export and separate reviewer verification. Monitor until both close or an authorized, time-limited exception is approved; repeat quarterly. Review segmentation and separation of duties in the next sample. Closure requires a changed-state evidence record, not merely a ticket number.

## Measurement
Review coverage = decisions recorded / sampled entitlements = 7/7. Removal verification = verified Remove decisions / Remove decisions = 1/3 (33.3%). Open removals = 3−1 = 2. Overdue unresolved = unresolved removals whose due date precedes report date = 1. Neither the original analysis nor this simulated walkthrough establishes enterprise-wide audit effectiveness.

References: [SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) AC-2, AC-2(3), AC-6 and AC-6(7); [CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) PR.AA-05.
