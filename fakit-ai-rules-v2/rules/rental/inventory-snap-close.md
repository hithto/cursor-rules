# Inventory reconciliation, snapshot, apply, and month-close rules

## Close month determination

- Close month must be based on `last closed month + 1`.
- Do not use `DateTime.Now` month as the source of truth for close month.
- True closed status must come from `FAKIT_INV_MONTH_CLOSE`, not only snapshot status.

## Snapshot/apply/close concepts

- `FAKIT_INV_MOVES_AUDIT_SNAP`: per-row audit snapshot. Beware duplicate `SNAP_MONTH + keys` unique constraints.
- `FAKIT_INV_APPLY_LOG`: per-row apply log with before/after values, diff/move quantities, strategy, apply metadata.
- `FAKIT_INV_MONTH_CLOSE`: authoritative close rollup and metrics.
- `FAKIT_INVBAL_BASELINE`: baseline snapshot for close.

## Run modes

- `report`: inspect only.
- `snap`: generate or refresh snapshot.
- `apply`: apply reconciliation fixes.
- `close`: perform month close.
- `AUTO`: normal schedule runs apply, close only on configured close fire date/rule.

## Apply force-fix exclusions

When APPLY force-fix is used:

- Do not process rows where `AUTO_IGNORE = 'N'`.
- Do not process rows where `USERMARK = 'T'`.

## Data safety

- `SNAP_MONTH` is a six-character `YYYYMM` string.
- Do not write seven-character or malformed month values.
- Close should be idempotent or explicitly guarded against repeat close.
- Log rows touched, total diff, and exceptional rows.
