# Retail Profitability (Simulated): Clean Transaction Records

All data in this project is synthetic practice data. It contains no real customer or student records.

## Files
| File | Role |
|---|---|
| retail-sales-raw.csv | Input: 525 raw rows |
| data-dictionary.xlsx | Input: field definitions |
| working-copy.csv | Working copy of the raw data (CSV format, dates shown as M/D/YYYY) |
| clean_transactions.csv | Output: 483 clean rows |
| quarantine.csv | Output: 17 rows set aside, with reason |
| quality_log.csv | Output: counts of every check and action |
| validation-results.csv | Evidence: 4 test cases with expected, observed, PASS/FAIL |

## Tools
Excel / CSV tools (and a Python check to confirm counts). Only the supplied files were used.

## Steps
1. Inspected the raw file for duplicate order IDs, invalid dates and missing prices.
2. Removed 25 exact duplicate rows, keeping the first copy.
3. Moved 10 rows with `invalid-date` and 8 rows with a blank `unit_price` to quarantine. ORD-0086 has both problems, so 17 unique rows were quarantined.
4. Cleaned 8 category labels (trailing spaces, lowercase), for example `home ` became `Home`.
5. Converted dates to ISO format (YYYY-MM-DD).
6. Added `line_total` = quantity x unit_price.
7. Reconciled the counts: 525 = 483 clean + 25 duplicates + 17 quarantined.

## Assumptions and decisions
- Exact duplicate rows are true duplicates, so the first copy is kept.
- Rows with a missing price or invalid date are quarantined, not repaired. No value is guessed or imputed.
- `line_total` is left blank for returned orders (returned = 1). This is because returned sales should not count as revenue. There are 39 such rows.
- Dates in M/D/YYYY are read as month/day/year, which matches the ISO dates in the raw file.

## Limitations
- The 17 quarantined rows are excluded from any profitability analysis until they can be corrected at the source.
- Only exact duplicates were removed. Rows sharing an order ID but differing in other fields would need review (none were found).
- Blank `line_total` for returned orders means revenue and profit for those orders is not calculated here.
- The data is simulated, so the results do not describe a real business.

## Reproducing
Open retail-sales-raw.csv, apply the steps above in order, and compare your counts with quality_log.csv and validation-results.csv.
