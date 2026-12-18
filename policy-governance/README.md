# Healthcare policy governance | Independent GRC portfolio project

**Synthetic scenario only.** Pine Harbor Health (PHH) is fictional; every role, system, approval, record, and metric in this project is fabricated for learning. No employer data, real patient information, production system, audit certification, or real approval is represented. Assessment snapshot: **December 18, 2026**.

## Business question
Can a small healthcare organization's current access-control policy and review process reasonably support authorization, least privilege, and accountability for systems that handle electronic protected health information (ePHI)? The objective is to produce a risk-based revision package, not to attest that controls operate effectively.

## Review workflow
1. Inventory five simulated policy records and compare next review dates to the snapshot.
2. Examine the simulated baseline policy criteria and sample process extracts in [evidence](evidence/simulated-baseline.md).
3. Record six gaps, impact/likelihood rationale and proposed corrective actions in [gap register](gap-register.csv).
4. Prepare a [draft access control policy](draft-access-control-policy.md), [approval and ownership matrix](approval-raci.csv), [review calendar](review-calendar.csv), and [training guide](training-guide.md).
5. Review the [executive brief](executive-summary.pdf) and [workbook](policy-governance-workbook.xlsx) for decisions and progress tracking. No new version has been approved, published, implemented or tested as of the snapshot.
6. Follow up with named roles, secure fictional approvals and collect operating evidence before marking gaps closed. A revised document alone is not closure.

![Snapshot dashboard](dashboard.png)

## Deliverables
| File | Intended audience | Purpose |
|---|---|---|
| [Policy inventory](policy-inventory.csv) | GRC / policy owner | Baseline approved records and review cadence |
| [Gap register](gap-register.csv) | GRC / risk owner | Six scored findings, proposed controls, dates and evidence criteria |
| [Draft access control policy](draft-access-control-policy.md) | Security / leadership | Proposed v2.0 requirements |
| [RACI matrix](approval-raci.csv) | Governance committee | Responsible, accountable, consulted and informed |
| [Review calendar](review-calendar.csv) | Policy owner | Baseline review obligations; planned steps tracked separately |
| [Approval log](approval-log.csv) | Policy administrator | Simulated historical approvals versus pending new version |
| [Training guide](training-guide.md) | Workforce / managers | Proposed launch content; training has not been delivered |
| [Governance workbook](policy-governance-workbook.xlsx) | GRC analyst | Formula-backed review status, gap scoring, ownership and aging |
| [Executive brief](executive-summary.pdf) | Leadership | One-page decision and risk summary |
| [Evidence excerpts](evidence/simulated-baseline.md) | Reviewer | Synthetic project source material linked by evidence ID |

## Approach and scoring
Likelihood and impact use illustrative 1–5 analyst judgments, not a statistically calibrated model. Likelihood: 1 unlikely, 2 low, 3 possible, 4 likely, 5 very likely. Impact: 1 negligible, 2 minor, 3 material, 4 major, 5 severe. Score = likelihood × impact (1–6 Low; 7–14 Medium; 15–25 High). Each row is a current risk judgment given simulated existing controls. A target score is the proposed post-remediation goal, not validated residual risk. Closure requires verification of the stated closure criteria by the risk owner; approval alone is insufficient. There is no claim of legal compliance.

Review status: overdue when a review due date is before December 18, 2026; due today or within 30 calendar days inclusive is Due ≤30d; after that is Current. Gap action overdue when not closed and its due date is before the snapshot. A draft discussed or circulated is not approved or effective. Workflows are proposed organization choices; specific deadlines and review cadences are **not** asserted as universal HIPAA mandates.

## Primary sources
- [NIST Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf): GV.PO-01/02, GV.RR-02, PR.AA-01/03/05.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final): AC-1/2/3/6, IA-2, AU-6, AT-2. Select and tailor according to organizational risk; a mapping is not proof of control implementation.
- [HHS Security Rule overview](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) and [HHS audit protocol](https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/audit/protocol/index.html): 45 CFR §§164.308(a)(3), (a)(4), (a)(5); 164.312(a), (b), (d); 164.316(a)–(b). Use authoritative rule text for legal determinations; this exercise does not certify compliance.
