# Docs（文件導覽）

本頁說明 `docs/` 的分類與功能導覽。術語、資料夾責任與各份根文件（`AGENTS.md`、`HANDOFF.md`、`TODO.md`、`REVIEW.md` 等）負責什麼，見根目錄 [README.md](../README.md) 的「專案術語」「Repository Map」與「文件分工」。本頁不是逐檔清單。

## 依任務查找（Find by task）

- 修改專案文件前：閱讀受影響文件的上下文，並遵守 [AGENTS.md](../AGENTS.md) 的文件分工規則（一個事實只有一個家，其他地方用連結）。
- 完成涉及行為、指令或保險庫格式的變更時：同步更新根目錄 `README.md`、[vigenere-vault/README.md](../vigenere-vault/README.md) 與下方對應文件。
- 修改 `vigenere-vault/` 前：依下方功能導覽閱讀對應文件。

## 功能導覽（Feature navigation）

| 功能／工作範圍 | 主要資料夾 | 從這裡開始讀 |
| --- | --- | --- |
| 密碼引擎、保險庫格式與多金鑰隔離 | `vigenere-vault/`（`core.py`） | [tech/technologies-and-architecture.md](tech/technologies-and-architecture.md) 第一、四節、[design/vigenere-vault-design.md](design/vigenere-vault-design.md) |
| 桌面 GUI（PySide6） | `vigenere-vault/`（`gui.py`） | [tech/technologies-and-architecture.md](tech/technologies-and-architecture.md) 第二節 |
| 終端 CLI 與控制台選單 | `vigenere-vault/`（`cli.py`、`main.py`） | [tech/technologies-and-architecture.md](tech/technologies-and-architecture.md) 第三節 |
| macOS `.app` 打包 | `vigenere-vault/`（`build.py`） | [tech/technologies-and-architecture.md](tech/technologies-and-architecture.md) 第六節 |
| 密碼分析、安全升級路線 | `docs/design/`、`TODO.md` | [design/vigenere-vault-design.md](design/vigenere-vault-design.md) 第三、四節、[TODO.md](../TODO.md) |

## 文件分類與放置規則（Classification & placement rules）

`docs/` 依「這份文件回答什麼問題」與「讀者是否必須遵守」分類，不依作者或讀者身分分類。目前只有 `tech/` 與 `design/`；其餘資料夾在有內容時才建立。

| 資料夾 | 回答的問題 | 約束力 | 例子 |
| --- | --- | --- | --- |
| `specs/` | 系統精確怎麼運作：架構、schema、資料流與行為 | 描述，以它為準 | 保險庫檔案格式 spec |
| `rules/` | 什麼不能退化、交付前要檢查什麼 | 必須遵守 | 子系統契約、驗證規則、文件規則 |
| `workflows/` | 本 repo 的一件事從頭到尾依序怎麼做 | 照步驟執行 | 發佈、打包流程 |
| `guide/` | 做判斷需要的知識：原則、影響範圍、維護與排查要點 | 照原則判斷 | 測試指南 |
| `templates/` | 本 repo 使用的填寫範本 | 選用，結果仍須符合契約 | — |
| `design/` | 為什麼這樣設計：理念、取捨、決策與演進 | 解釋，不直接約束 | [design/vigenere-vault-design.md](design/vigenere-vault-design.md) |
| `tech/` | 用了什麼技術、目前怎麼實作 | 描述現況 | [tech/technologies-and-architecture.md](tech/technologies-and-architecture.md) |
| `agents/` | 跨專案可攜的 Agent 護欄、Eval、工作流與踩坑紀錄 | 依各檔用途 | 唯一例外目錄，見下方說明 |
| `miscellaneous/` | 暫時不屬於以上類別的參考資料 | 不約束 | — |
| `local/` | 只留在這台電腦的私人筆記與草稿 | 不約束；不進 Git，正式文件不連到這裡 | — |

放置判斷：

- **流程 vs 知識 vs 條件**：固定的端到端步驟放 `workflows/`；判斷原則與影響範圍放 `guide/`；結果必須符合的條件放 `specs/` 或 `rules/`。workflow 與 guide 連到 spec，不抄寫 schema。
- **spec vs rules**：定義只寫在 `specs/`；`rules/` 每條寫「什麼不能退化」並連到 spec 章節。全 repo 的不可退化契約目前在 [AGENTS.md](../AGENTS.md)。
- **要求 vs 由來**：要求留在 `rules/` 或 `guide/`；由來與演進放 `design/`，互相連結。
- **`agents/` 例外**：對應 Ludwigia Toolkit 的可攜 `docs/agents/` 範本套組，需要時整包引入；與 `AGENTS.md`、`rules/` 重複的內容以連結代替。

## 維護方式（Maintenance）

- 只更新實際受影響的文件；不維護逐檔索引。
- 導覽或分類改變時更新本頁；資料夾責任改變時同步更新根目錄 `README.md` 的 Repository Map。
- 檔名使用 kebab-case 並帶類別後綴（`README.md` 除外）：`-spec.md`、`-rules.md`、`-workflow.md`、`-guide.md`、`-templates.md`、`-design.md`；`tech/`、`miscellaneous/` 不設後綴；`agents/` 檔名跟隨範本。
