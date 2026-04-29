# Project context

本專案是企業內部後台系統，主要涵蓋租賃模組、庫存、異動單、合約、查詢維護與報表功能。開發時優先維持既有架構與可維護性，不為了展示新技術而大幅改寫現有流程。

## Technology stack

- Backend: ASP.NET 8 / C# / Controller-based API.
- Frontend: Vue 3 + Vite + Bootstrap 5，可能混有既有 jQuery helper 與 Razor Views。
- Database: Oracle.
- Data access: 既有 `SqlHelper`、`DBFunc`、OleDb / Dapper-like query style。
- Reports/exports: NPOI 為主要 Excel 匯出方式。

## Main directories

- `Program.cs`: application entry, middleware, service registration.
- `Controllers/`: API endpoints and MVC controllers.
- `Services/`: business logic and orchestration.
- `Models/`: models, DTOs, view models.
- `Commons/`: shared helpers, DB helpers, base classes.
- `Views/`: Razor pages and server-rendered views.
- `wwwroot/`: static assets, JS/CSS, Vite outputs.
- `SSO/`: SSO related code.
- `appsettings*.json`: configuration files.

## Non-negotiable constraints

- Do not mass-migrate Controller-based APIs to Minimal API unless explicitly requested.
- Do not replace `DBFunc` / `SqlHelper` with EF Core as a broad rewrite unless explicitly requested.
- Do not remove Razor Views or existing jQuery flows without a compatibility plan.
- Do not change existing URL, action name, field name, or API contract without a migration strategy.
- Do not mix unrelated refactors with a functional bug fix.
- When FA32 and FA40 differ, describe them separately.
