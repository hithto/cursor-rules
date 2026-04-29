# Document number, confirmation, restore, and print rules

## Document number rules

- TRNO format often combines prefix/dept/warehouse cues, DOUNO, `yyMMdd`, and a two-digit serial.
- When a user-defined last two digits are supported, still check for collision.
- If a generated TRNO exists, increment serial until unused.
- Do not rely only on frontend uniqueness checks.

## FA32 internal document behavior

- Unconfirmed FA32 internal documents may show TRNO with leading `T`.
- On confirmation, remove the leading `T` according to existing behavior.
- Keep website and maintenance-station behavior aligned.

## Date and confirmation rules

- If unconfirmed, TRDAT may be changed and TRNO may need regeneration.
- If confirmed, do not allow TRDAT changes.
- Confirmation records `CONFIRMTIME` where the existing view/model exposes it.

## Restore rules

- Same-day restore is the primary restore constraint for printable document types.
- After the allowed restore window, restoration should be blocked even if close-date logic appears permissive.
- Backend must enforce restore restrictions; frontend only provides hints.

## Print rules

- `ISPRINT == 'Y'` enables print-preview flows before confirmation.
- Detail maintenance modals should not block/cover print preview after confirmation print is triggered.
