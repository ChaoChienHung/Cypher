# Cypher - 資訊安全與密碼學技術庫

本專案主要用於整理與存放各類**資訊安全（Cybersecurity）**與**密碼學（Cryptography）**相關的技術實作、演算法、工具與研究資源。目前的核心模組是 `vigenere-vault`（Vigenère Vault 2.0）：以 Python 實作、結合古典密碼學演算法與現代資安防禦思維的機密管理器，提供 PySide6 桌面 GUI、Rich 終端 CLI 與傳統控制台選單三種介面，共用 `core.py` 密碼引擎。

## 核心模組：Vigenère Vault 2.0

`vigenere-vault` 支援在單一加密文字檔（`Secrets.txt`）中儲存多組不同金鑰的機密，具備**可抵賴性（Plausible Deniability）**、**隨機加鹽（Salt / Nonce）**與**非週期性金鑰流延伸**等特性；每筆機密可附帶標題、類型與標籤等結構化屬性並據以篩選。模組功能與檔案說明見 [vigenere-vault/README.md](./vigenere-vault/README.md)。

### 核心技術全景（Technologies Involved）

| 領域 | 核心技術 | 說明與資安效益 |
| :--- | :--- | :--- |
| **古典密碼** | **擴充版維吉尼亞密碼 (Extended Vigenère)** | 支援大小寫英文字母（$mod\ 26$）與 33 種常見 ASCII 特殊符號集合（$mod\ 33$）的雙軌位移代換。 |
| **密碼學 KDF** | **SHA-256 偽隨機流位移 (Keystream PRNG)** | 以 $\text{SHA256}(\text{Salt}_8 + \text{Key})$ 產生 64 位元十六進位字串作為位移量，消滅傳統維吉尼亞密碼的循環週期性。 |
| **語意安全** | **8 位數 CSPRNG 隨機加鹽 (Nonce / Salt)** | 每次加密透過 `secrets.randbelow` 產生獨立 8 位數隨機碼，確保相同明文每次加密產生的密文皆不同，徹底防禦彩虹表與重送比對。 |
| **資料隔離** | **明文前綴驗證與可抵賴性 (Plausible Deniability)** | 密文格式為 `Salt(8) + Encrypt(Key + Secret)`。僅持有正確 Key 的使用者能通過前綴檢驗並解密，多位使用者的資料共存於同一個檔案且互不知曉對方的存在。 |
| **桌面 GUI** | **PySide6 (Qt 6.12)** | 跨平台高效能桌面介面，具備信號槽（Signals & Slots）架構、QSS 暗黑科技玻璃主題、即時關鍵字過濾搜尋與系統剪貼簿整合。 |
| **終端 CLI** | **Rich & Argparse 雙模架構** | 支援彩色終端面板與格式化表格；支援 `list`、`add`、`delete`、`create` 子指令供腳本自動化，並透過 `getpass` 隱藏金鑰輸入防側錄。 |
| **原生打包** | **PyInstaller macOS .app Bundle** | 透過專屬 `build.py` 一鍵將 Python 與 Qt6 依賴封裝為獨立雙擊即開的 `.app` 桌面軟體，支援路徑自適應。 |

數學公式、架構細節與技術矩陣見 [docs/tech/technologies-and-architecture.md](./docs/tech/technologies-and-architecture.md)。

## 快速開始（Quick start）

1. 安裝 Python 3 與依賴套件（`PySide6` 為 Qt6 GUI 庫、`rich` 為終端美化庫）：
   ```bash
   pip install -r vigenere-vault/requirements.txt
   ```
2. 啟動桌面視窗：`python vigenere-vault/gui.py`（或 `python vigenere-vault/main.py --gui`）。
3. 輸入 Master Key，開啟或新建 `Secrets.txt` 保險庫。

其他啟動方式（雙擊 `.app`、CLI、控制台選單）見下方「日常工作流」。

## 專案術語（Terminology）

- **保險庫（Vault）**：加密文字檔，預設為 `Secrets.txt`；每一行是一筆加密機密。真實保險庫已由 `.gitignore` 排除。
- **Master Key（金鑰）**：使用者輸入的主金鑰；同一保險庫可同時存放多把金鑰的機密，彼此不可見。
- **Salt / Nonce**：每筆機密獨立產生的 8 位數隨機碼，以明文存放在該行開頭。
- **金鑰流（Keystream）**：`SHA256(Salt + Key)` 的 64 個十六進位字元，作為逐字元位移量。
- **前綴驗證（Prefix verification）**：加密前將明文組成 `Key + Secret`；解密後開頭符合 `Key` 才視為屬於該金鑰，否則靜默略過，達成可抵賴性。
- **`VaultEntry`**：`core.py` 中的機密資料物件（行號、Salt、明文、原始行），以保險庫實體行號作為唯一識別。
- **結構化屬性（Properties）**：機密的 `title`、`category`、`tags`、`created_at`，以 JSON 封裝後整筆加密；舊版純文字機密維持相容。

## Repository Map（程式庫導覽）

```text
Cypher/
├── vigenere-vault/            # Vigenère Vault 模組：core.py 密碼引擎、gui.py、cli.py、main.py、build.py
│   ├── requirements.txt       # 執行依賴（PySide6、rich）
│   └── README.md              # 模組功能與檔案說明
├── docs/                      # 技術與設計文件
│   ├── tech/                  # 技術棧與目前實作
│   ├── design/                # 設計理由、密碼學淵源與演化
│   └── README.md              # docs/ 分類、放置規則與功能導覽
├── AGENTS.md                  # Agent 指引與 repo 不可退化契約
├── HANDOFF.md                 # 最近停點
├── TODO.md                    # 未完成與長期待辦
├── REVIEW.md                  # 已完成、待作者驗收的工作
└── README.md                  # 專案入口
```

`vigenere-vault/build/`、`vigenere-vault/dist/` 與 `*.spec` 為 `build.py` 產出，已由 `.gitignore` 排除。

## 日常工作流（Everyday workflow）

1. 修改 `vigenere-vault/` 原始碼（加解密邏輯只放在 `core.py`）。
2. 執行 `AGENTS.md` 的「Commands」檢查（語法編譯與 CLI 冒煙測試）。
3. 以 GUI 或 CLI 對一份測試用保險庫（非真實 `Secrets.txt`）驗證新增、查詢、刪除與匯出。
4. 需要桌面 App 時重新執行 `python vigenere-vault/build.py`。

### 1. 雙擊開啟獨立桌面軟體（macOS .app，最推薦）

使用專案內建的打包腳本一鍵編譯：

```bash
python vigenere-vault/build.py
# 或進入目錄執行
cd vigenere-vault && python build.py
```

- **開啟方式**：編譯完成後，至 `vigenere-vault/dist/` 目錄中，對著 **`VigenereVault.app` 直接雙擊點兩下**即可開啟，無需終端機或環境依賴。
- **在 Finder 中定位 App**：
  ```bash
  open -R vigenere-vault/dist/VigenereVault.app
  ```

### 2. 透過原始碼啟動現代桌面視窗（PySide6 GUI）

```bash
python vigenere-vault/gui.py
# 或透過 main.py 啟動
python vigenere-vault/main.py --gui
```

**GUI 主要功能**：

- **解密清單**：輸入 Master Key 後即時解密，並可透過上方搜尋列、標籤下拉選單與類型過濾進行即時多條件篩選。
- **一鍵複製**：雙擊任意一筆機密或點選「📋 複製選取機密」即可直接存入系統剪貼簿。
- **多格式匯出**：一鍵將解密結果匯出為 Markdown 筆記（`.md`）或純文字檔（`.txt`）。
- **批次新增**：提供多行文字輸入區塊，一次加密多筆資料並自動為每筆資料分配獨立 Salt。

### 3. 使用進階彩色終端工具（CLI）

```bash
# 互動式彩色選單
python vigenere-vault/cli.py

# 1. 查詢並列出屬於特定金鑰的機密表格（可加 -t 標籤、-c 類型、-q 關鍵字篩選）
python vigenere-vault/cli.py list -k "你的Key"

# 2. 查詢並直接匯出為 Markdown 檔案
python vigenere-vault/cli.py list -k "你的Key" --export my_secrets.md --format md

# 3. 新增一筆機密（可加 --title、--tags、-c）
python vigenere-vault/cli.py add -k "你的Key" -s "github_pat_123456"

# 4. 刪除特定行號的機密
python vigenere-vault/cli.py delete -k "你的Key" -l 3

# 5. 建立空白保險庫
python vigenere-vault/cli.py create my_vault.txt
```

省略 `-k` 時會以 `getpass` 安全提示輸入；`-f` 可指定保險庫路徑（預設搜尋 `./Secrets.txt`，再找上層目錄）。

### 4. 傳統控制台互動選單

```bash
python vigenere-vault/main.py
```

支援選單式引導建立加密檔、查詢解密、新增/刪除機密，亦可帶參數 `--gui` 或 `--cli` 快速切換模式。

## 文件分工（Documentation ownership）

這是全 repo 唯一完整的文件分工表；其他文件只用一句話指向這裡。`docs/` 內部的分類與放置規則見 [docs/README.md](./docs/README.md)。

- **專案與文件入口**
  - `README.md`：專案入口，包含技術全景、快速開始、術語、地圖、日常工作流與本表。
  - [vigenere-vault/README.md](./vigenere-vault/README.md)：Vigenère Vault 模組功能與檔案說明。
  - [docs/README.md](./docs/README.md)：`docs/` 分類、放置規則與功能導覽。

- **Agent 指引與詳細文件**
  - `AGENTS.md`：Agent 必要指引、檢查指令與 repo 不可退化契約。
  - [docs/tech/technologies-and-architecture.md](./docs/tech/technologies-and-architecture.md)：密碼學演算法、GUI／CLI 架構、工程細節與打包技術的現行實作。
  - [docs/design/vigenere-vault-design.md](./docs/design/vigenere-vault-design.md)：密碼學淵源、設計心智模型、密碼分析（KPA 等攻擊面）與升級路線。

- **工作追蹤**
  - `HANDOFF.md`：最近停點。
  - `TODO.md`：未完成與長期待辦（Argon2id KDF、AES-256-GCM、自動鎖定計時器等路線圖）。
  - `REVIEW.md`：已完成、待作者驗收的工作。

## 注意事項與安全聲明

1. 本專案僅供資訊安全技術研究、密碼學教育與個人概念驗證（PoC）學習用途。
2. 敏感資料檔案（如 `Secrets.txt`、`decodedSecrets.*`）已由 `.gitignore` 嚴密排除，**請勿將任何真實機密檔案提交至公開版本庫**。
