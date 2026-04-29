# API response contract

## Standard shape

```json
{
  "success": true,
  "message": "操作成功",
  "data": {},
  "errors": [],
  "statusCode": 200
}
```

## Rules

- Every new API should use this shape unless it must preserve an existing legacy contract.
- `success` indicates business/API success, not just HTTP success.
- `message` should be user-readable Traditional Chinese for UI-facing APIs.
- `errors` stores validation or batch errors.
- `statusCode` mirrors the intended HTTP status or business status.
- Do not leak exception detail, SQL text, bind values, connection strings, or stack traces to frontend users.

## Suggested semantics

- Success query: `success=true`, `message="查詢成功"`, `data=<payload>`.
- Success save: `success=true`, `message="儲存成功"`.
- Validation failure: `success=false`, `message="資料驗證失敗"`, `errors=[...]`.
- Business lock: `success=false`, `message=<specific reason>`.
- System exception: log detail server-side, return generic user-safe message.
