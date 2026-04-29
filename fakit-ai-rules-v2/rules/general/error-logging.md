# Error handling and logging rules

## ASP.NET production safety

- Do not show developer exception pages or raw stack traces in production-facing responses.
- Log the exception server-side with enough context to diagnose.
- Return a stable, user-safe error message to the frontend.

## Logging content

Log:

- Controller/action or service name.
- User/account/project id when safe and available.
- Request id or correlation id if available.
- Business keys such as TRNO, INVIOHID, INVHADID, PROJECT_ID when relevant.

Do not log:

- Passwords, tokens, cookies, connection strings.
- Full personal data if unnecessary.
- SQL text with sensitive literal values.

## Error categories

- Validation error: user-correctable.
- Business lock: status/stage/close-date restriction.
- Data conflict: duplicate document number, optimistic conflict, unique constraint.
- System error: unexpected exception.
