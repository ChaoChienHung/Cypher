# AGENTS

Root instructions and **repo-wide non-regression invariants** for **Cypher**（Python 3 + PySide6 6.5+ / Rich 13+；核心模組 `vigenere-vault/`）。共用術語、Repository Map、日常工作流與唯一完整的文件分工表在 `README.md`（「文件分工」）；`docs/` 分類與功能導覽在 `docs/README.md`。

## Related

- `README.md`：術語、Repository Map、日常工作流與文件分工表。
- `docs/`：規格、契約、流程、指南與技術現況；從 `docs/README.md` 進入。
- `skills/`：可攜任務流程（目前沒有）；依下方「文件與 Skills」的方式檢查。

## Commands

目前沒有自動化測試套件（Pytest 套件列在 `TODO.md`）。修改程式後至少執行：

```bash
python3 -m py_compile vigenere-vault/*.py      # 全模組語法編譯檢查
python3 vigenere-vault/cli.py --help           # CLI 冒煙測試（需已安裝 rich）
python3 vigenere-vault/build.py                # 需要時重建 macOS .app（產出在 vigenere-vault/dist/，不提交）
```

GUI 變更需實際以 `python3 vigenere-vault/gui.py` 開啟測試用保險庫驗證；回報時說明哪些有驗證、哪些沒有。

## Boundaries

### Always

- **先從索引進入（無條件）**：任何非瑣碎任務開始前，先做「文件與 Skills」的兩步（`docs/README.md` 路由、`skills/` 觸發條件），並讀 `README.md`（術語、Repository Map、文件分工）。接手工作時讀 `HANDOFF.md` 並核對 `git status --short`。
- 加解密、Salt、金鑰流與保險庫讀寫邏輯只放在 `vigenere-vault/core.py`；`gui.py`、`cli.py`、`main.py` 只呼叫 `core.py`，不另寫一份演算法。
- 只用另建的測試保險庫驗證；不讀取、不修改、不輸出真實的 `Secrets.txt` 內容。
- 修改文件時閱讀上下文，避免矛盾或重複；行為或指令改變時同步更新 `README.md`、`vigenere-vault/README.md` 與 `docs/` 中受影響的段落。
- 停下或交接時更新 `HANDOFF.md`（目標 ≤ 2,000 tokens、上限 6 KiB UTF-8；沒有待續工作就寫 `None`），不要複製 `TODO.md` 的待辦。

### Ask first

- 安裝新依賴（例如 `argon2-cffi`、`cryptography`）、刪除資料、推送或發佈，除非任務已授權。
- 會改變保險庫檔案格式或破壞舊密文相容性的變更：先回報已驗證的事實與最小可行方案，再請作者決定。

### Never

- 提交機密、金鑰、token、真實保險庫或解密產出（`Secrets.txt`、`decodedSecrets.*` 必須留在 `.gitignore`）。
- 提交 `build/`、`dist/`、`*.spec` 等打包產出。
- 把 `TODO.md` 或 `REVIEW.md` 中未指派的項目當成進行中的工作。
- 在日誌、例外訊息或終端輸出中印出 Master Key。

## 文件與 Skills（Documentation & Skills）

本文件不放「任務 → 文件」的路由：路由集中在一處，才能持續增加而不讓本文件膨脹。沒有 Agent 會自動載入這兩個資料夾，所以任何非瑣碎任務開始前：

1. **`docs/`**：讀 `docs/README.md`，並打開它為這個任務指向的每份文件。新增路由時改 `docs/README.md`，不改本文件。
2. **`skills/`**：本 repo 目前沒有。新增後用 `grep -H '^description:' skills/*/SKILL.md` 列出觸發條件；描述中的 `Use when ...` 符合任務時，完整讀該 `SKILL.md` 並照做。

本 repo 專屬流程放 `docs/workflows/`；可攜、自足的流程放 `skills/`（放置規則見 `docs/README.md`）。

## Repo-wide non-regression invariants

- **單一密碼引擎**：`core.py` 是加解密與保險庫格式的唯一來源；三種介面（GUI、CLI、控制台選單）行為一致。
- **保險庫格式相容**：每行為 `Salt(8) + Encrypt(Key + Secret)`；新增結構化屬性（JSON 封裝）時，舊版純文字機密必須仍可解密。
- **可抵賴性**：前綴不符的行必須靜默略過，不得透露檔案中有多少把金鑰或其他人的機密。
- **前綴剝除**：以 `decrypted[len(key):]` 嚴格切片，不得改回 `lstrip`。
- **行號定位**：刪除以保險庫實體行號（`VaultEntry.line_number`）定位，重複機密也要能精準刪除。
- **CSPRNG**：Salt 只能由 `secrets` 模組產生，不得改用 `random`。
- **隱藏輸入**：終端金鑰輸入使用 `getpass`；GUI 金鑰欄預設遮罩。

## Engineering discipline & tracking

- **把重複錯誤變成可執行的檢查**：重現反覆出現的問題，收緊 `core.py` 介面並加入自動化測試；只有無法可靠檢查的判斷才寫成文字規則。
- **文件分工**：`README.md`「文件分工」是唯一完整的檔案分工表；其他地方用一句話連過去。`docs/README.md` 在導覽改變時更新；`README.md` 的 Repository Map 只在資料夾責任改變時更新。
- **任務生命週期**：約定的任務以 checkbox 記在 `TODO.md`（含範圍與驗收條件）；完成待驗收時移到 `REVIEW.md`（附摘要、驗證證據與驗收重點）；作者確認後移除，後續工作另開 `TODO.md` 任務。
