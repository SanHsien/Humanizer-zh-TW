# 分岔登記表

本檔登記本 fork（`SanHsien/Humanizer-zh-TW`）對**上游持有檔案**的每一筆修改。新增的維護檔案不算分岔，清單見 [`FORK.md`](../FORK.md)。

本表由 [`tools/check_divergence.py`](../tools/check_divergence.py) 機器強制檢查（每列固定 5 欄）。

| 上游檔案 | 上游原狀 | 本 fork 狀態 | 為什麼分岔 | 跟進上游時怎麼處理 |
| --- | --- | --- | --- | --- |
| `.gitignore` | 上游忽略規則（含整目錄 `docs/`）。 | 尾端新增 `# Fork maintenance` 區塊（`.venv/`、`.pytest_cache/`、`.ruff_cache/`、`__pycache__/`、`*.py[cod]`、`upstream-review-report.md`、`dependency-freshness-report.md`），並以 `!docs/` + `docs/*` 僅放行 4 份維護文件。 | 維護工具與測試會產生 Python／ruff 快取與報告檔；上游 `docs/` 規則會誤擋維護用 4 份文件入版控。 | 上游新增忽略規則時合併在 fork 區塊之上，保留 `# Fork maintenance` 區塊。 |
| `README.md` | 上游繁體中文說明。 | 頂部新增 fork 來源、`README.en.md` 與維護文件入口，保留上游全文。 | 公開標明 fork 來源並連接英文鏡像與維護文件。 | 上游更新正文時人工合併，保留頂部 fork 區塊。 |
| `SKILL.md` | 第 466 行寫作 `../text-watermark-cleaner-zh-tw/SKILL.md`（指涉「同 repo」但從根目錄逃出 repo 根）。 | 修正為 `text-watermark-cleaner-zh-tw/SKILL.md`。 | 修復 `tools/check_links.py` 檢出之上游斷鏈（`SKILL.md` 位於 repo 根目錄）。 | 上游修正相同連結後即可移除本列並採用上游版本。 |
