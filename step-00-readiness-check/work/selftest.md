# Checker report: self-test

Made by `the work-checker skill (scripts/check.py)` on 2026-12-29 16:53. It is a fixed set of rules, with no AI in it: the same files always give the same report. Don't edit this file; run the checker again instead.

**Inputs:** made-up files with planted mistakes, in a temporary folder

## Exceptions to look into (0)

None found. The checker found nothing to look into; you still make the decisions it can't (the policy, the edges, the reader).

## Results

| Test | Result |
| --- | --- |
| total finds the sum | passed |
| compare finds a changed amount | passed |
| compare finds a doubled row | passed |
| compare finds an extra row | passed |
| compare finds a missing row | passed |
| ages finds a wrong day count | passed |
| ages finds a wrong band | passed |
| allocations finds a double application | passed |
| allocations finds an unknown invoice | passed |
| allocations finds an overspent payment | passed |
| figures places a group total | passed |
| figures flags an unknown figure | passed |
| a review written below a report's seal isn't flagged | passed |
| stepcheck finds files kept in work/ and inside listed folders | passed |
| stepcheck skips an alternative and a step with no Check yourself round | passed |
| stepcheck finds a missing file | passed |
| stepcheck finds a log row with no result | passed |
| stepcheck finds an edited report | passed |

Seal (lets `stepcheck` confirm this report is unedited): ca6a19ea3d9eb414
