# Service layer, DTO, and validation rules

## DTO naming

- Request DTO: `XxxRequest`, `XxxSearchRequest`, `XxxSaveRequest`.
- Response DTO: `XxxResponse`, `XxxListItem`, `XxxDetailDto`.
- Do not expose database entity fields blindly if the UI only needs a subset.

## Validation placement

- Frontend validates required values for UX.
- Backend enforces all business rules.
- SQL should not be the first place where avoidable validation failures appear.

## Service boundary

- Put orchestration and business checks in service/helper classes when available.
- Keep DB helper usage consistent with existing project patterns.
- For multi-step writes, make transaction behavior explicit.
- For FA32/FA40 differences, use shared helpers only when parameters make differences obvious.
