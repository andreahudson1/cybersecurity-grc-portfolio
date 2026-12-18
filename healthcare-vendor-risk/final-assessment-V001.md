# Final assessment: Example Health Tech (V001)
**Assessment recommendation only — synthetic case study.**
Prepared by Andrea Hudson | Independent GRC Portfolio Project | October 12, 2026

## Scope and business impact
V001 provides a fictional patient portal and messaging service processing modeled ePHI and PII. Criticality is High because confidentiality, integrity and availability failures could compromise patients or clinical operations. The modeled contract began January 1, 2026 and ends January 1, 2027. This is a renewal review and an evaluation of proposed production expansion, not a new implementation; it does not establish the status of the actual or simulated existing deployment. V002 (supply inventory, PII), and V003 (telemedicine, PHI/PII) were preliminary screens, not full assessments. A separate full scope and recommendation would be required for each.

## Evidence and limitations
A mock database configuration shows only a limited at-rest sample; MFA configuration indicates intent, not proof of enforcement across the privileged population. The scan metadata indicates a reported quarterly cadence but omits complete coverage and remediation SLA. A draft incident plan lacks agreed recovery targets and exercise records. Independent assurance and an executed Business Associate Agreement (BAA) have not been provided. No controls were tested in a live environment. Statuses are Partial, Not evidenced, or Not met under stated modeled criteria; absence of evidence is not automatically a finding of legal noncompliance.

## Decision
**Hold renewal approval/production expansion and authorization of live ePHI processing pending authorized review.** A draft exception proposes synthetic-only nonproduction evaluation, with no production credentials, integrations or live ePHI. This may proceed only after documented authorization, appropriate compensating controls, scope and expiration. No approval is recorded. Refer existing-service implications promptly to the authorized business owner, security and privacy/legal; do not unilaterally disrupt clinical continuity.

| Risk | Current score / rating | Proposed mitigation / closure criterion | Due |
| --- | --- | --- | --- |
| R001 | 20 High | Review independent penetration testing and verify closure of significant findings | Dec 1 |
| R009 | 20 High | Privacy/legal confirms data flows and executed BAA before authorized ePHI handling | Oct 30 |
| R002 | 12 Medium | Agree RTO/RPO and review completed recovery/tabletop exercise | Nov 15 |
| R006 | 12 Medium | Obtain SOC 2 Type II or suitable alternative assurance, review scope, exceptions and evidence | Dec 1 |
| R007 | 12 Medium | Verify backup encryption, transport protection and restore evidence | Nov 15 |
| R008 | 9 Medium | Review scan scope, remediation SLA, closure and aging reports | Nov 15 |

Dates are explicit earlier pre-renewal commitments; V001 testing/assurance deadline is 50 days from Oct 12, and exercise/evidence deadline is 34 days, both earlier than the original 90- and 60-day maximum suggestions. Mandatory requirements cannot be waived through a risk score or a risk exception. Annual testing and SOC 2 are modeled contractual assurance criteria, not universal HIPAA requirements. A suitable alternate independent assessment may be considered under a documented review. A BAA is a distinct gate if a business associate handles ePHI.

The Clinical Services Owner owns business risk. Vendor security and operations owners coordinate remediation; privacy/legal resolves the legal gate; security validates evidence. Only the authorized risk acceptance authority can accept remaining risks. The [draft exception EX-001](evidence/draft-exception-request.md) is not approved.

## Risk scoring, reporting and follow-up
Likelihood × impact, each scored 1–5, gives the score. High: 15–25; Medium: 7–14; Low: 1–6. Current ratings account for initial reported/evidenced controls, subject to uncertainty; inherent risk is the before-controls estimate. Target residual scores estimate the impact of successful mitigations. Validated residual is left unrated until independent evidence review and authorized closure. These are ordinal judgments, not measured probabilities.

As of Oct 12, V001 has six open risks (two High, four Medium). Across the three vendors: twelve open risks, three High, nine Medium, none overdue on the snapshot date; no verified closures, so mean days to close is not applicable. Screening of V002/V003 is not approval. Review open risks weekly and after material evidence changes; reassess before renewal. After any authorized remediation, monitor quarterly scan evidence, exceptions and annual assurance per negotiated policy.

RTO is the target time to restore service; RPO defines the tolerable loss of data measured in time. Neither replaces incident containment or notification timelines.

See [risk register](risk-register.csv), [control mapping](control-mapping.csv), [questionnaire](security-questionnaire.csv), [evidence index](evidence-index.csv), and [workbook instructions](workbook-instructions.md) for traceability, scoring and sources.
