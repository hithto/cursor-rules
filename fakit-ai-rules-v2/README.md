# FAKIT AI Rules v2 — Cursor + Claude Code + Codex

這是重新整理後的 AI coding rules 套件，已將「通用工程規則」與「租賃模組 domain 規則」拆開，並同時支援 Cursor、Claude Code、Codex / AGENTS.md 類工具。

## 放置方式

把以下檔案與資料夾複製到專案根目錄：

```text
.cursor/rules/*.mdc
AI_RULES.md
CLAUDE.md
AGENTS.md
rules/general/
rules/rental/
```

## 目錄說明

```text
fakit-ai-rules-v2/
├─ README.md
├─ AI_RULES.md                 # 所有 AI 工具共用索引
├─ CLAUDE.md                   # Claude Code 專案記憶入口
├─ AGENTS.md                   # Codex / AGENTS-compatible 工具入口
├─ .cursor/rules/              # Cursor Project Rules
├─ rules/general/              # 通用工程規則 Markdown
├─ rules/rental/               # 租賃模組 domain 規則 Markdown
├─ templates/nested-agents/    # 可選的 Codex nested AGENTS 範本
└─ docs/                       # 相容性與遷移說明
```

## 分層重點

| 層級 | 位置 | 用途 |
|---|---|---|
| 通用規則 | `rules/general/`、`.cursor/rules/general-*` | Vue 3、Vite、Bootstrap、ASP.NET 8、API、Oracle、資安 |
| 租賃規則 | `rules/rental/`、`.cursor/rules/rental-*` | FA32、FA40、FA45、月結、預選、合約、批號、報表 |
| Claude Code | `CLAUDE.md` | Claude Code 每次 session 的專案記憶入口 |
| Codex | `AGENTS.md` | Codex 啟動時的專案指令入口 |
| Cursor | `.cursor/rules/*.mdc` | Cursor 專案規則，自動依檔案 glob 套用 |

## 建議使用方式

- Cursor：直接讓 `.cursor/rules/*.mdc` 進入版本控制。
- Claude Code：保留 `CLAUDE.md`，並依任務讀取 `AI_RULES.md` 與詳細規則。
- Codex：保留 `AGENTS.md`，必要時可把 `templates/nested-agents` 的範本複製到特定子資料夾。

## 這版比前一版改了什麼

- 將原本 `31-*` 到 `37-*` domain 規則拆成 `rental-*`。
- 將 Vue/ASP.NET/API/Oracle/Security 等抽成 `general-*`。
- 新增 `AI_RULES.md` 做跨工具共用索引。
- 新增 `CLAUDE.md`，讓 Claude Code 有清楚的 project memory 入口。
- 新增 `AGENTS.md`，讓 Codex 和其他 AGENTS-compatible 工具可讀。
- 新增 `rules/general/` 與 `rules/rental/` Markdown 版本，避免只有 Cursor 能讀 `.mdc`。
