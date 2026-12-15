# TODO

本清單整理 `vigenere-vault` 後續在**密碼學安全性強化**、**GUI/CLI 使用者體驗**與**測試驗證**等維度的待辦規劃。已完成的里程碑見 [docs/design/vigenere-vault-design.md](docs/design/vigenere-vault-design.md)「演進紀錄」；完成後待驗收的工作移到 `REVIEW.md`。

## 任務規則（Task rules）

- 一個 checkbox 一項任務，寫清楚預期結果與驗收方式。
- 只有影響實作時才記錄範圍與相依關係。
- 長期構想留在這裡，直到被採納、否決或完成。
- 一個任務可以是大方向，底下再縮排兩格列出選填子項（`  - [ ]`）；子項是朝父項推進的步驟時，驗收條件寫在父項，子項各自交付時寫在子項。
- 子項全部勾選或刪除後才勾父項；`python3 tools/check_docs.py` 會標出「父項已勾、子項未勾」。

## 任務分類（Task classification）

- `P0..P4` 表示重要性與影響，不代表實作成本。
- `Agent-friendly`：規則與驗收明確，可少量確認即委派。
- `Author-driven`：取決於作者的判斷、品味、命名或方向。
- 快速判斷：核心是「把它做出來」偏 Agent-friendly；核心是「決定它該是什麼」偏 Author-driven。高優先不代表 Author-driven。

## Agent-friendly

### 🔐 密碼學與安全性強化（Cryptographic Enhancements）

- [ ] **導入慢速金鑰衍生函數（KDF）**
  - **Context:** 單次 `SHA-256(Salt + Key)` 計算極快，容易被 GPU 暴力破解。
  - **Scope:** `core.py` 金鑰流產生。
  - **Acceptance:** 導入 `Argon2id` 或 `scrypt`，強制增加計算時間與記憶體開銷，有效防禦硬體窮舉攻擊。
- [ ] **擴充隨機 Nonce 空間**
  - **Context:** 8 位數字隨機碼約 $9 \times 10^7$ 種可能（約 26.5 bits）。
  - **Acceptance:** 擴充為 16 或 32 位元組的十六進位/Base64 隨機 Nonce，徹底消除空間窮舉可能性。
- [ ] **位移量熵（Entropy）全覆蓋**
  - **Context:** SHA-256 十六進位字元位移量僅 $0 \sim 15$，小於字母表長度（26）造成模數偏差。
  - **Acceptance:** 改用 SHA-256 raw bytes（$0 \sim 255$）進行位移計算，達成字母表完全均勻覆蓋。

### 🖥️ GUI / 使用者體驗提升（PySide6 GUI Enhancements）

- [ ] **閒置自動鎖定機制（Auto-lock Timer）**
  - **Acceptance:** 使用者離開螢幕或視窗閒置超過特定時間（如 5 分鐘），自動清除記憶體中的金鑰與解密列表，保護機密防窺。
- [ ] **金鑰強度即時評分條（Password Strength Meter）**
  - **Acceptance:** 輸入 Master Key 時即時分析長度、字元複雜度與熵值，提供視覺化強度指示。
- [ ] **淺色 / 深色主題切換（Theme Toggle）**
  - **Acceptance:** 支援隨系統外觀自動切換，或在介面提供 Light/Dark 模式切換按鈕。
- [ ] **機密編輯功能（Edit In-place）**
  - **Acceptance:** 允許直接雙擊修改已解密的機密並即時重新加密儲存，無需先刪除再重新新增。
- [ ] **更多格式匯出/匯入（CSV / JSON）**
  - **Acceptance:** 支援結構化備份與匯出，方便與其他密碼管理器（如 Bitwarden、1Password、KeePass）互相遷移。

### 💻 CLI 終端功能優化（CLI Enhancements）

- [ ] **標準輸入/輸出管道支援（Pipe & Stdin/Stdout）**
  - **Acceptance:** 支援 `echo "my_token" | python cli.py add -k "$KEY"` 與 `python cli.py query -k "$KEY" | grep token`。
- [ ] **Shell 自動補全（Shell Autocomplete）**
  - **Acceptance:** 為 Zsh 與 Bash 提供子指令與旗標補全腳本。
- [ ] **全域環境變數與設定檔支援**
  - **Acceptance:** 支援 `~/.config/vigenere-vault/config.json` 設定預設保險庫路徑。

### 🧪 測試與密碼分析（Testing & Security Verification）

- [ ] **自動化單元測試套件（Pytest）**
  - **Acceptance:** 涵蓋各種邊界字元、空字串、全特殊符號、多金鑰併發查詢等極端情況；完成後將測試指令加入 `AGENTS.md`「Commands」。
- [ ] **已知明文攻擊模擬腳本（Known-Plaintext Attack PoC）**
  - **Acceptance:** 撰寫示範 PoC 驗證舊版演算法的密碼分析特徵，作為資安教學研究案例。
- [ ] **效能基準測試（Benchmark）**
  - **Acceptance:** 測試當單一保險庫超過 10,000 筆機密時的查詢與解密效能評估。

## Author-driven

- [ ] **升級現代 AEAD 加密模組選項**
  - **Decision needed:** 是否提供 `AES-256-GCM` 或 `ChaCha20-Poly1305` 作為可切換的現代加密後端，以及新舊格式如何共存（需新增 `cryptography` 依賴）。
  - **Acceptance:** 保留原有隨機加鹽與多金鑰共存隔離哲學，但將底層代換密碼提升至軍規標準；升級地圖見 [docs/design/vigenere-vault-design.md](docs/design/vigenere-vault-design.md) 第四節。

## 討論（Discussion）

None
