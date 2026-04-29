# Modal and form workflow rules

## Modal modes

Use explicit modal modes:

```js
const modalMode = ref('create'); // create | edit | view | copy
const isModalOpen = ref(false);
```

## Form rules

- Maintain a clean editable form object separate from selected table rows.
- Reset form state when opening create modal.
- Reload original detail before editing if stale data can cause conflicts.
- Disable fields that cannot be modified due to confirmed status, closed month, or stage locks.
- Display blocked reasons near the footer or field group.

## Save flow

1. Validate required fields on frontend for basic missing values.
2. Let backend enforce business rules and locks.
3. Show backend `message` and `errors` consistently.
4. Refresh list and detail after successful save.
5. Do not close modal on save failure.
