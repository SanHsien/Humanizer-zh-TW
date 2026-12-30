# AGENTS.md — Humanizer-zh-TW

本倉庫為 [`kevintsai1202/Humanizer-zh-TW`](https://github.com/kevintsai1202/Humanizer-zh-TW) 之維護 fork（`SanHsien/Humanizer-zh-TW`，MIT 授權）：中文去 AI 味編輯技能（繁體中文版，同步自 op7418/Humanizer-zh 與 blader/humanizer v3.0.0）。

## 規則

- 專案指令檔僅維護本檔，不新增 `CLAUDE.md` 或 `GEMINI.md`。
- 所有推送與 PR 僅指向 `SanHsien/Humanizer-zh-TW`（`upstream` remote 已設 `no_push`）。
- 修改任何上游持有檔案時，必須同步更新 5 欄式 `docs/DIVERGENCE.md` 並通過 `python tools/check_divergence.py`。
- 不執行上游未審查之安裝指令，不將第三方技能自動寫入全域 agent 設定。

## 驗證指令

```powershell
pwsh -NoProfile -File tools/dev_check.ps1
python -m ruff check tools tests_fork
python tools/check_upstream_updates.py --strict
```
