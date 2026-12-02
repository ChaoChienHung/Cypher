# Vigenère Vault (基於加鹽 SHA-256 與維吉尼亞密碼的機密管理工具)

本模組為自製的機密管理器（Secret Manager），結合了隨機加鹽（Salt）、SHA-256 雜湊金鑰延伸、擴充版維吉尼亞密碼（Vigenère Cipher）加解密，以及多金鑰共存隔離的驗證機制。安裝與各種啟動方式見根目錄 [README.md](../README.md)；文件分工見該檔「文件分工」。

---

## 核心設計理念與演算法架構

1. **隨機加鹽與雜湊延伸（Salted SHA-256 Key Derivation）**：每筆機密隨機產生 8 位數 Salt，以 $\text{SHA256}(\text{Salt}_8 + \text{Key})$ 的 64 個十六進位字元作為位移金鑰序列；相同 Key、相同機密重複加密也會得到不同密文。
2. **擴充版維吉尼亞密碼（Extended Vigenère Cipher）**：以十六進位值（$0 \sim 15$）作為動態位移量，支援大小寫英文字母與 33 個常見特殊符號（含空格）。
3. **金鑰驗證與多金鑰共存隔離（Compartmentalization & Verification）**：明文封裝為 `Key + Secret`，儲存為 `Salt(8) + Encrypted(Key + Secret)`；解密後開頭符合 `Key` 才剝離前綴並顯示，否則視為其他金鑰的機密靜默跳過。同一個 `Secrets.txt` 可存放多組金鑰的機密，而不洩漏到底有多少個 Key 存在。

公式與實作細節見 [docs/tech/technologies-and-architecture.md](../docs/tech/technologies-and-architecture.md)；四步演化心智模型、密碼學淵源與攻擊面分析見 [docs/design/vigenere-vault-design.md](../docs/design/vigenere-vault-design.md)。

---

## 功能列表

1. **建立加密機密檔案（Create Encoded Text）**：
   - 支援輸入自訂檔名與金鑰。
   - 支援同金鑰批次加密多筆機密。
2. **解密機密檔案（Decode Encoded Text）**：
   - 依據輸入的 Key 解析並過濾屬於該 Key 的所有機密，並可依標籤、類型與關鍵字篩選。
   - 支援多種輸出管道：
     - 命令列直接顯示（終端機）
     - 輸出為純文字檔（`decodedSecrets.txt`）
     - 輸出為 Markdown 筆記格式（`decodedSecrets.md`）
3. **修改機密（Modify Encoded Text）**：
   - 新增機密（Append），可附帶標題、類型與標籤
   - 刪除特定機密（Selective Removal，以保險庫行號定位）

---

## 模組檔案架構

- **[`core.py`](./core.py)**：底層核心密碼引擎與保險庫管理器（包含 8 位數安全加鹽、SHA-256 偽隨機流位移、字首安全去除與多金鑰解密過濾）。
- **[`cli.py`](./cli.py)**：進階命令列工具（支援 Rich 終端表格、隱藏式金鑰輸入、互動選單與自動化子指令 `list`、`add`、`delete`、`create`、`interactive`）。
- **[`gui.py`](./gui.py)**：現代桌面視窗圖形介面（基於 **PySide6 / Qt 6**，科技暗黑主題，具備即時關鍵字搜尋、密碼遮罩切換、表格展示、一鍵複製剪貼簿、批次新增與檔案匯出）。
- **[`build.py`](./build.py)**：自動化編譯打包腳本（將 Python 與 PySide6 打包成雙擊即開的獨立 `.app` 桌面軟體）。
- **[`main.py`](./main.py)**：主控制台入口（整合互動選單，亦可帶 `--cli` 或 `--gui` 參數直接啟動）。
- **[`requirements.txt`](./requirements.txt)**：執行依賴（`PySide6`、`rich`）。
