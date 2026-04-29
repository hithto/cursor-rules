# Lot sorting and rent pricing rules

## Lot sorting function

`GET_LOTNO_SORT_KEY(p_lotno, p_contract_type, p_action)` returns ranking keys for expanding lots into detail rows.

## Contract types

- `INTERNAL`: usually mapped from `FAKIT_INVCONH.CKIND`.
- `LEASE`: usually mapped from `FAKIT_INVCONH.CKIND`.

## Actions

- `ISSUE`: issuing/領料.
- `RETURN`: returning/退料.

## Sorting principles

- ISSUE + INTERNAL: numeric lots not starting with `0000` tend to prefer larger numbers first; `0000*` lots go to the end.
- ISSUE + LEASE: numeric lots excluding `0000*` tend to prefer smaller numbers first.
- RETURN: `0000*` lots are prioritized, then non-numeric, then remaining numeric ascending depending on the exact rule.

Always check the current Oracle function and examples before modifying sort behavior.

## Pricing terms

- `UPRI`: initial negotiated unit price.
- `ADJ_UPRI`: adjusted/re-negotiated unit price.
- `EFFECTIVE_DATE`: initial price effective date.
- `ADJ_DATE`: adjusted price effective date.

## Rent monthly impact

When changing rent monthly data logic, check downstream reports such as ReportFA72 and any comma-separated `INVCONDID_ORIGIN` assumptions.
