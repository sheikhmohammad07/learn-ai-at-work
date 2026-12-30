# Checker report: total of copperleaf/invoices.csv

Made by `the work-checker skill (scripts/check.py)` on 2026-12-29 22:11. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** `copperleaf/invoices.csv`; filters: customer_id=C001

## Exceptions to look into (0)

None found. The checker found nothing to look into; you still make the decisions it can't (the policy, the edges, the reader).

## Results

| Measure | Result |
| --- | --- |
| Rows in the file | 187 |
| Rows that pass the filters | 7 |
| Sum of `amount` | 18,616.68 |

**By `status`:**

| `status` | Rows | Sum of `amount` |
| --- | --- | --- |
| Open | 5 | 10,211.79 |
| Paid | 2 | 8,404.89 |

## Files read

Each file's size, line count and fingerprint, so you can confirm the checker read your copy:

- `copperleaf/invoices.csv`: 10,480 bytes, 188 lines, sha256 48397c694685

Seal (lets `stepcheck` confirm this report is unedited): cd868a62e2cfaf2d
