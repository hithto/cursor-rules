# Frontend API client rules

## Unified response contract

All frontend API calls should expect the backend response shape:

```json
{
  "success": true,
  "message": "操作成功",
  "data": {},
  "errors": [],
  "statusCode": 200
}
```

## Handling rules

- Centralize API response handling instead of repeating `if (res.success)` everywhere.
- Treat `success === false` as a business/API error and show `message` plus `errors` when useful.
- Do not expose raw exception stack traces to users.
- Keep request DTO field names aligned with backend model names.
- Avoid changing field casing unless both frontend and backend are updated together.

## Suggested helper shape

```js
function unwrapApiResponse(response) {
  const payload = response?.data ?? response;
  if (!payload?.success) {
    const msg = payload?.message || payload?.errors?.join('
') || '操作失敗';
    throw new Error(msg);
  }
  return payload.data;
}
```

## Error display

- Save/create/update success: toast or compact success alert.
- Validation error: field-level message when possible.
- Query error: alert area above table or toast.
- Multiple backend errors: expandable list or modal.
