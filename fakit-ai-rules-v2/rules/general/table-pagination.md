# Table and paging contract

## Request shape

Use the shared paging request model:

```json
{
  "page": 1,
  "pageSize": 20,
  "sortBy": "CreateTime",
  "ascending": false
}
```

## Frontend state

```js
const paging = reactive({
  page: 1,
  pageSize: 20,
  sortBy: 'CreateTime',
  ascending: false
});
```

## Backend response expectation

Paginated responses should include enough metadata for the UI:

- `items` or `data`
- `totalCount`
- `pageNumber` or `page`
- `pageSize`
- `totalPages`
- `hasPreviousPage`
- `hasNextPage`

## UX rules

- Reset `page` to 1 after changing search conditions.
- Do not reset `pageSize` after search unless the user changes it.
- Keep sort field stable across reloads.
- When deleting the last row on a page, move to the previous page if needed.
- Show total count near the pagination controls.
