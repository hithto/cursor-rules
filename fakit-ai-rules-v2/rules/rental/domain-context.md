# FAKIT rental module domain context

These rules apply when touching rental, inventory, document movement, contract, close, report, preselect, or FA32/FA40/FA45-related code.

## Key modules

- FA32: internal movement document.
- FA40: rental movement document.
- FA45: query/maintenance screens using movement views.
- ReportFA43/ReportFA44/ReportFA72: reports and exports.
- Inventory reconciliation / snapshot / month close pipeline.
- Contract maintenance and contract item usage checks.

## Key database objects

- Movement headers/details: `FAKIT_INVIOH`, `FAKIT_INVIOD`, `FAKIT_INVHAD`, `FAKIT_INVDTA`.
- Views: `FAKIT_INVIOH_VIEW`, `FAKIT_INVHAD_VIEW`, `FAKIT_INVBAL_VIEW`, `FAKIT_INVBAL_PRODUCT_VIEW`.
- Contract: `FAKIT_INVCONH`, `FAKIT_INVCON_ITEM`, `FAKIT_INVCON_GOODS`.
- Demand/QS: `FAKIT_INVIOD_QS`, `FAKIT_QS_REPORT`.
- Reconciliation: `FAKIT_VW_INV_MOVES_SUM`, `FAKIT_VW_INV_MOVES_SIGNED`.
- Snapshot/close: `FAKIT_INV_MOVES_AUDIT_SNAP`, `FAKIT_INV_APPLY_LOG`, `FAKIT_INV_MONTH_CLOSE`, `FAKIT_INVBAL_BASELINE`.
- Preselect: `FAKIT_INV_PRESEL_H`, `FAKIT_INV_PRESEL_D`.

## General domain rule

Do not treat rental documents, internal documents, demand documents, inventory balance, and contract pricing as independent islands. Many bugs come from changing one flow without checking the others.
