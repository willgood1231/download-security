# Download Security（AI 時代的輕量級下載安檢站）

> 作者：**Will Chang（彬）**  
> 授權：MIT License（歡迎學員與開發者免費取用、修改，請保留原創作者署名）

這是一套專為 **AI Coding Agent / AI 助理** 設計的「外部下載物資安暨電腦適配安檢 SOP（Skill）」。  
在下載第三方 AI Skill、GitHub 開源專案、自動化腳本或小工具時，讓你的 AI 助理先幫你把關——**不擾民、不直接執行、先看懂你的電腦配置、標記來源與風險，最後由你決定是否放行。**

---

## 核心設計理念

1. **兩級分流，日常工作不擾民**
   - **免進檢疫區**：PDF、報價單、Word/Excel、圖片、影音等純資料檔正常使用即可（僅留意不開啟陌生 Office 巨集與雙副檔名偽裝檔）。
   - **必須進檢疫區**：會「執行程式碼」或「影響 AI 行為」的項目（AI Skill、GitHub 專案、`.py` / `.ps1` / `.bat` / `.sh` 腳本、`.exe` / `.msi` 工具、模型權重 `.pkl` / `.pt`）。
2. **先懂你的電腦，再談適不適合**
   - 每個人電腦硬體與系統不同，安檢前 Agent 會先用唯讀指令盤點當前裝置（OS、CPU、RAM、GPU/VRAM、硬碟空間與 Python/Node/Docker 等環境），再白話解釋這份工具能不能在這台電腦順跑。
3. **來源溯源與理性標記（個案評估，不盲目封殺）**
   - 清楚標記作者與官方 Repo，遇到具簡體中文或中國大陸社群／網域來源時，明確標註來源並區分「知名官方／大型開源專案」與「個人網友創作／魔改腳本」，由使用者依個案決定。
4. **分流檢查與可選沙盒**
   - 純文字與腳本由 Agent 逐行靜態掃描；二進位檔（`.exe` / `.msi`）則計算 SHA-256 供 VirusTotal 比對，必要時可選擇在 **Windows Sandbox**（或 macOS / Linux 的 Docker／虛擬機）隔離試跑。

---

## 資料夾結構

```text
download-security/
├── README.md
├── LICENSE
├── .gitignore
├── quarantine/                  # 預設檢疫區（不納入版控）
│   └── .gitkeep
└── skills/
    └── download-security/
        └── SKILL.md             # AI Agent 讀取的核心安檢技能檔
```

---

## 安裝與使用方式

1. 將 `skills/download-security/` 資料夾複製到你使用的 AI Agent 技能目錄中（例如 `.agents/skills/`、`.claude/skills/` 或其他相容 Agent Skills 規範的目錄）。
2. 在工作區建立或指定一個檢疫資料夾（預設 `./quarantine/`）。
3. 把想檢查的第三方 Skill、GitHub 專案或腳本放進去，對 AI 說：
   > 「幫我用 `download-security` 檢查 `quarantine/` 裡面的這個項目，看看安不安全、適不適合我這台電腦。」

---

## 免責聲明（Disclaimer）

本專案與所附之 Skill 僅用於輔助進行靜態程式碼風險檢視、來源標記與本機環境適配提示，**無法取代專業防毒軟體、端點防護（EDR）或保證 100% 無資安風險**。任何外部檔案之最終下載、安裝與執行決策，均須由使用者自行評估並承擔相關責任。
