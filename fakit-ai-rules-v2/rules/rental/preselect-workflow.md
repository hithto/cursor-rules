# Preselect workflow rules

## Tables

- Header: `FAKIT_INV_PRESEL_H`.
- Detail: `FAKIT_INV_PRESEL_D`.

## Header fields

- `PRESEL_ID`
- `PROJECT_ID`
- `INVIOHID` usually references QS1 `INVIOHID` at demand stage.
- `WAHNO` is metadata/location when saved.
- `VERSION_NO`
- `STATUS`: `A` active, `X` void.

## Detail fields

- `PRESEL_D_ID`
- `PRESEL_ID`
- `ITNBR`
- `ORD_NO`
- `INVCONGROUPID`
- `WAHNO`
- `INVCONDID`, usually source contract detail `INVCONDID_ORIGIN`.

## Selection key

Use the stable distinct key:

```text
ITNBR#INVCONGROUPID#WAHNO
```

Avoid matching only by `ITNBR` because it creates false positives across warehouses/contract groups.

## Workflow

- Saving preselects updates H/D but should not necessarily insert issue details immediately.
- Actual issue detail insertion can be deferred to confirmation/import flow.
- Saved `ORD_NO` is the authoritative order for selected items.
- Loading should merge candidates and saved selections, preserving saved order.
- Do not filter out saved preselects by current location unless the requirement explicitly says so.
