# Reports and Excel export rules

## General report rules

- Keep report query parameters explicit.
- Use stable column names that match the UI/export headers.
- Do not silently change grouping or subtotal behavior.
- For NPOI exports, preserve formatting and merged/subtotal rows where existing users rely on them.

## Known report areas

- ReportFA43: movement report with detail/summary and subtotals by department/month/season/year.
- ReportFA44: inventory movement by customer/our warehouse with stock totals from `FAKIT_INVBAL_VIEW`.
- ReportFA72: rent monthly/pricing-related report impacted by `INVCONDID_ORIGIN` handling.

## Verification

When changing reports, verify:

- UI query result.
- Excel output row count.
- Group totals/subtotals.
- Date/month filtering.
- Null handling and warehouse/contract grouping.
