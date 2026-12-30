# REVIEW.md

## 2026-12-30 初次 Fork 安全掃描、架構補齊與深度覆核

- **基準版本**：`kevintsai1202/Humanizer-zh-TW` `main` `51d4c48f9469ac35d30d9aae35bb82690c9593f9`（PR `#2`、Issue `#2`［upstream issues 功能已停用］）
- **授權**：`MIT`（見 [`LICENSE`](LICENSE)；另 `text-watermark-cleaner-zh-tw/scripts/` 附有上游 MIT 授權副本 `LICENSE-watermarks-remover.txt`）。
- **靜態安檢**：執行 `verify_agent_skill_pack_safety.py --pack .`（掃描 `35` 檔、未掃描 `0` 個）：
  - `[PASS]` `EXIT=0`、`FAIL 0` 項、`REVIEW 2` 項：
    - `.git/hooks/pre-receive.sample`（第 14 行）— Git 預設範例 hook（未啟用）。
    - `tests/fixtures/cases.json`（`/17/input`）— 測試語料文字含「視為同意」，非指令注入。
  - 人工核查 `text-watermark-cleaner-zh-tw/scripts/*.py`（`clean_text.py`、`common.py`、`inspect_text.py`、`score_stylometry.py`、`text_unicode.py`）：無網路外傳、無 `eval`/`exec`；`common.py` 僅含保守子行程資源限制 helper（`subprocess_rlimits`），其餘腳本未呼叫 `subprocess`。

### 已發現並修復項目

- **[Low] 根目錄 `SKILL.md` 相對連結逃出 repo 根目錄（`SKILL.md:466`）**
  - 上游原寫指向 `../text-watermark-cleaner-zh-tw/SKILL.md` 的相對連結，指涉「同 repo」但從根目錄向上跳一層導致 `check_links.py` 判定逃出 repo。
  - 修法：修正為 `text-watermark-cleaner-zh-tw/SKILL.md`，並登記於 `docs/DIVERGENCE.md`。
  - 狀態：**Fixed in `be18c66` (`2026-12-30`)**
- **[Low] `tools/upstream_baseline.json` 欄位格式與維護閘門補齊**
  - `repo` 改為完整 `https://github.com/kevintsai1202/Humanizer-zh-TW.git` URL 以符合 `check_upstream_updates.py` 要求；`tools/dev_check.ps1` 與 `.github/workflows/ci.yml` 納入上游 `tests/check_structure.py` fixture 驗證；補齊 `README.en.md` 與 `tests_fork/test_fork_tools.py` frontmatter 契約測試。
  - 狀態：**Fixed in `be18c66` (`2026-12-30`)**

### 上游保留與既有風格提醒

- `text-watermark-cleaner-zh-tw/` 子目錄完整保留供查閱，本 fork 預設不自動啟用。
- 上游既有 `CHANGELOG.md` 維持原貌不改寫。
- 上游 `tests/check_structure.py` 與 `text-watermark-cleaner-zh-tw/scripts/score_stylometry.py` 另有 7 項 `ruff` 風格建議（`FURB167` ×6、`RUF100` ×1），不影響執行與 `cp1252` 輸出，未為風格改動上游程式。

### 驗證紀錄（`2026-12-30`）

- `pwsh -NoProfile -File tools/dev_check.ps1`：`check_structure.py` fixture `passed: true`、`check_links.py` `17` 份文件 `0` 缺檔、`check_divergence.py` `3/3` 相符、`tests_fork` `6` 項全過。
- `python -m ruff check tools/check_links.py tools/check_divergence.py tests_fork/test_fork_tools.py`：`All checks passed!`
- `cp1252` 模擬（`PYTHONIOENCODING=cp1252`、`PYTHONUTF8=0`）：`check_structure.py`、`check_links.py`、`check_divergence.py` 均 exit `0`。
- `python tools/check_upstream_updates.py --strict`：`No new upstream commits.`、`Triaged through #2.`（upstream issues disabled）。
