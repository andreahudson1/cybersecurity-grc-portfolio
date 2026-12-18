# PHH-AC-001 | Access control policy (v2.0 draft)

> **SYNTHETIC DRAFT — NOT APPROVED OR EFFECTIVE.** Pine Harbor Health is fictional. This is a portfolio exercise, not legal advice or an employer policy. The v1.0 baseline remains the simulated current policy pending formal approval and rollout of v2.0.

| Field | Value |
|---|---|
| Owner | Security Manager |
| Proposed approver | CIO / designated executive authority |
| Consulted | Privacy Officer, HR, application/data owners, IAM Operations |
| Document status | Proposed v2.0, pending review and approval |
| Effective date | TBD after written approval and deployment readiness |
| Review cycle | At least annually and upon significant change (proposed organizational requirement) |
| Revision rationale | G001–G006 in gap-register.csv |

## 1. Purpose and scope
Protect the confidentiality, integrity and availability of ePHI and other sensitive information by granting only approved, necessary access. Apply to workforce members, contractors, service accounts and vendor access to PHH-managed or PHH-connected systems within project scope, including identity platforms, clinical applications and remote access.

## 2. Authorization and least privilege
Every human identity must be uniquely assigned and linked to an effective employment or contract relationship. Require a documented request, manager and system/data-owner approval appropriate to requested role, least-privilege assessment, and separation-of-duties check before standard provisioning. Elevated access requires Security Manager review and a separate admin identity where feasible. IAM Operations must verify granted entitlement matches the approved request. Preserve the ticket and approval evidence; no self-approval.

Service and nonhuman accounts must have a named accountable owner, documented purpose, scoped privileges, managed credentials, prohibited routine interactive use unless explicitly justified, and recurring review. Vendor access must be time-limited and linked to an authorized need; coordinate applicable privacy, contracting and risk review.

## 3. Joiner, mover, leaver
HR or sponsoring manager submits approved start/change/end notices in the tracking system. On role change, re-evaluate prior entitlements and remove obsolete access by the effective transition date. On planned termination, disable access no later than effective separation. For unplanned/high-risk termination, initiate disablement immediately when notified; target within four hours, escalating delays to the Security Manager. IAM Operations documents disablement time, system scope, exceptions and reviewer verification. These times are proposed organizational targets, not HIPAA-prescribed deadlines.

## 4. Authentication
Require unique IDs and approved authentication mechanisms. Require MFA for remote and privileged access; evaluate ePHI application access and other systems based on risk. Prevent routine shared human credentials. Any temporary alternative must have documented risk review, compensating controls, approval, owner and expiry. Apply approved session timeout configuration appropriate to system and workflow. Never share passwords or MFA factors.

## 5. Emergency access
Use controlled, time-limited emergency access when necessary for patient safety or continuity. Record the authorized user, reason, system, start/end time, and actions to the extent feasible; alert Security Operations, revoke temporary access at end of need, and require independent review by the next business day. If technical constraints prevent unique emergency IDs, retain identity attribution through documented compensating measures. Emergency access may not become routine access.

## 6. Recertification and monitoring
Require documented review of privileged and third-party entitlements quarterly and all other scoped access at least annually; additionally review after role changes, termination or material risk changes. Data owners certify or request removal; IAM Operations tracks execution; Security Manager independently verifies closure through a timestamped entitlement export or equivalent evidence. Proposed deactivation threshold for dormant interactive accounts: 90 calendar days without activity, subject to documented service, clinical contingency, or approved exceptions. Review privileged and emergency access events per risk-based monitoring procedures.

## 7. Exceptions and escalation
GRC records requested deviation, rationale, risk, compensating controls, affected systems, owner, review/expiry date, and recommendation. CIO or formally delegated risk authority approves or rejects; requester cannot approve their own exception. Escalate overdue mitigations and expired exceptions to Security Manager and CIO; track through independent closure evidence. Investigate potential unauthorized access and refer to the incident response procedure.

## 8. Review, communication and records
GRC logs draft, review, approval, effective date and version. Security Manager owns annual and change-triggered review. Privacy Officer assesses privacy/regulatory implications. Publish only approved version to the controlled repository; archive superseded versions; communicate changes and assign training/attestation before effectiveness where feasible. Track completion, exceptions and effectiveness; retain Security Rule-required policy documentation for the applicable six-year period under 45 CFR §164.316(b)(2)(i), and apply approved retention schedule to other artifacts. No policy completion implies technical implementation.

## 9. Mapping and acceptance
- NIST CSF 2.0: GV.PO-01/02; GV.RR-02; PR.AA-01/03/05.
- NIST SP 800-53 Rev. 5: AC-1, AC-2, AC-3, AC-6, IA-2, AU-6, AT-2.
- HIPAA references: 45 CFR §§164.308(a)(3), (4), (5), 164.312(a), (b), (d), and 164.316. References guide evaluation, not blanket requirements for each proposed technology or cadence.

**Approval record:** pending. **Implementation/testing:** pending. **Training:** draft; not delivered. **Next step:** consult stakeholders, approve change with authorized executive, set effective date, document rollout and test operating effectiveness against gap closure criteria. No signature or actual approval claimed.
