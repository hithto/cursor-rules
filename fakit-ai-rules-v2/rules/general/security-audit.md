# Security and audit rules

## General security

- Never commit secrets, passwords, API keys, connection strings, or tokens.
- Keep environment-specific settings in configuration, not code.
- Validate authorization for write actions.
- Parameterize SQL.
- Avoid exposing internal exception details to the browser.

## Enterprise auditability

For high-impact actions, preserve who/when/what:

- Confirm/restore documents.
- Close month / apply inventory fixes.
- Change contract stage-sensitive fields.
- Modify pricing effective dates.
- Delete or void documents/details.

## UI safety

- Disable blocked operations and show a reason.
- Re-check business locks on backend; frontend disabled state is not enough.
- Keep destructive actions behind confirmation.
