# 01｜專案背景規劃與開發路線圖（Overview & Roadmap）

## 1. 商業定位與品牌調性

- **核心定位**：自用優先、順便變現的「個人工作自動化軍火庫」（實戰知識庫＋工具原始碼下載站）。
- **品牌調性**：聚焦「**工作自動化實戰、日常效率工具、可重複部署腳本**」，**避免過度強調 AI 行銷話術**，以務實工程筆記與踩坑紀錄建立信任感。
- **技術原則**：全靜態架構（零伺服器成本、零資料庫維運），託管於 GitHub Pages（`https://showonyan.github.io/work-automation-playbook/`）。

## 2. 標準目錄結構

```text
work-automation-playbook/
├── index.html          # 首頁：實戰儀表板、關鍵字搜尋、分類/分層篩選、卡片牆、localStorage 閱讀進度
├── data/
│   └── projects.json   # 單一資料來源（Single Source of Truth），驅動儀表板與卡片牆
├── content/            # 各項目的 Markdown 實戰拆解文（免費引流層全文）
└── docs/               # 專案背景規劃、JSON 規格、變現分層、更新日誌與導流清單
```

## 3. 分階段路線圖（P0–P2）

- **P0（建倉與第一版上線）**：
  - GitHub 公開 Repo 初始化與 GitHub Pages 啟用（已完成）。
  - 第一版 `index.html`、`data/projects.json` 範本、`docs/` 初稿部署與本機／線上驗證（本輪交付）。
- **P1（首發 3–4 個實戰項目上架）**：
  - 項目 1：省成本四支本機腳本工具組（`build_tools.mjs`、`qa_gate.sh`、`radar_fetch.py`、`video_prep.sh`）
  - 項目 2：Gmail 至 Discord Webhook 零成本推播橋接（Google Apps Script）
  - 項目 3：靜態微型工具站自動化工廠流程（計算機模板）
  - 項目 4：多節點工作自動化派工與驗收工作流架構拆解
- **P2（視覺一致性與縮圖自動化）**：
  - 訂定品牌視覺規範，建立 HTML/Canvas 高對比卡片縮圖產生器，統一站內外分享圖卡風格。

## 4. 公開儲存庫安全紅線（強制執行）

1. 嚴禁提交任何帳號密碼、API Key、Webhook URL、私密金鑰、個人聯絡方式或未去敏化設定檔。
2. 所有設定範例僅能以 `.example` 形式出現，並使用無意義佔位字串（如 `YOUR_WEBHOOK_URL_HERE`）。
3. 任何對外付費上架、改價、開通金流或綁定外部帳號動作，皆須經總授權人（Yan）明確核准後方可執行。
