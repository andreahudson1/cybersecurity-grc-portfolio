# REV-002 | Synthetic verification packet
Training-only sample (not a real export or ticket). Ticket JIRA-1234; U001; Finance environment.
- 2026-10-12: owner approved removal of access_finance_admin.
- 2026-10-14: mock ticket records entitlement removal.
- 2026-10-15: independent IAM reviewer compares the simulated before/after entitlement set.
  - Before: U001 | access_finance_admin | assigned
  - After: U001 | access_finance_admin | absent
- Result: closure verified for this specific entitlement, not a claim that the account itself was deleted.
