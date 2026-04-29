# Oracle, DBFunc, SqlHelper, and OleDb rules

## Parameter binding

- Use bind parameters such as `:PROJECT_ID`, `:TRNO`, `:INVIOHID`.
- Do not concatenate user input into SQL.
- With OleDb, be careful about parameter binding order and provider-specific behavior.
- Keep parameter names stable and verify every placeholder has a matching value.

## Existing data access style

- Respect existing `SqlHelper` and `DBFunc` conventions.
- Do not replace DB access with EF Core unless explicitly requested.
- Prefer small, testable SQL blocks over huge dynamic SQL strings.
- When SQL becomes too complex, consider extracting views or CTEs, but do not change DB objects without explicit permission.

## Common Oracle/OleDb pitfalls

- `ORA-00918`: ambiguous column; alias selected/sorted columns.
- `ORA-00923`: malformed select/from syntax.
- `ORA-00932`: datatype mismatch, often DATE/NUMBER/string issues.
- `ORA-01489`: string concatenation too long.
- `ORA-02290`: check constraint, often one-character flags.
- `ORA-12899`: value too large, e.g. fixed length columns.
- `ORA-00001`: unique constraint, often duplicate document/snapshot keys.
- OleDb invalid parameter errors: usually missing parameters or wrong bind order.

## SQL change output

When changing SQL, provide:

- Full SQL or full method, not fragments.
- Bind parameter list.
- Tables/views touched.
- Compatibility notes.
- Verification query when possible.
