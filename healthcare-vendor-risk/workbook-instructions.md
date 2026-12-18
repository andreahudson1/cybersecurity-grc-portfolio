# Assessment workbook & methodology
**Synthetic scenario — no production systems or patient data.**

Open [healthcare-vendor-risk-workflow.xlsx](healthcare-vendor-risk-workflow.xlsx) in Excel. Start with Dashboard then follow Vendors → Questionnaire → ControlMap → Evidence → RiskRegister → Decision brief. The CSVs are the parallel fixed-date inputs and outputs; dashboard.png is a fixed snapshot.

## Scoring model
| Score | Likelihood | Impact |
|---|---|---|
| 1 | Rare | Negligible |
| 2 | Unlikely | Minor |
| 3 | Possible | Moderate |
| 4 | Likely | Major |
| 5 | Almost certain | Severe |

Product determines rating: 1–6 Low, 7–14 Medium, 15–25 High. Select likelihood based on exposure, threat, weaknesses and uncertainty; impact on confidentiality, integrity, availability and operations. Document the rationale for every score. The simple matrix is a modeled analyst choice, not a NIST-prescribed formula or objective probability.

- Inherent score = before-control likelihood × impact.
- Current score = current estimated likelihood × impact after existing reported controls, accounting for evidence limitations.
- Target score = projected likelihood × impact if remediation succeeds.
- Validated residual score and rating remain blank until evidence review supplies both residual values.
- Date identified: for this exercise, the common assessment date, October 12, 2026. Days to close is blank unless closed with verified date; for expanded assessments, add a risk-specific date identified.
- Open and overdue metrics include Open, In Progress and Pending Validation; authorized acceptance is monitored separately and not counted as an overdue mitigation. Overdue is flagged when an active risk has a due date before the dashboard as-of date. The open risk dashboard may be used at this fixed-date scenario; for newly added rows, extend formula/filter ranges and chart source. Validate data entry after any revisions.
- Risk owners make decisions within delegated authority; action owners perform remediation. Closure requires evidence that conditions have been met.

## Workbook functionality
RiskRegister has numeric input validation (1–5), status dropdowns, calculated scores and rating bands, filters, freeze panes, linked evidence IDs and conditional formatting. Dashboard has four calculated metrics and a risk-by-vendor chart. Evidence tab contains relative links to synthetic records; keep the workbook and evidence folder together. Do not enter real PHI or confidential employer materials into this portfolio.

## Assessment statuses
**Verified in simulation:** supplied synthetic artifact directly supports the stated criterion and its stated scope (not a real control test). **Partial:** sample supports some but not all of the criterion. **Not evidenced:** insufficient evidence. **Not met:** modeled requirement explicitly unmet. Separate vendor answers from assessor judgment. Review actual evidence scope, version/date, completeness, operating population and exceptions; independent testing as appropriate before claiming effectiveness.

Reference NIST SP 800-53A Rev. 5 for assessments; NIST CSF 2.0 and SP 800-53 Rev. 5 for control mapping; NIST SP 800-30 Rev. 1 for risk concepts; NIST SP 800-66 Rev. 2 and HHS audit protocol for relevant HIPAA considerations. See [source links](README.md#methodology-and-references).
