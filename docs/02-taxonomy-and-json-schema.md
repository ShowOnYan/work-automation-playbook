# 02｜分類規範與 data/projects.json 欄位規格書

## 1. 項目分類代碼（`category`）

全站統一使用以下 4 個主分類，避免初期分類過碎：

| `category` 代碼 | `category_label` 顯示名稱 | 收錄範圍 |
| --- | --- | --- |
| `scripts` | 腳本工具組 | 本機 CLI 腳本、批次處理、自動化品管與資料抓取工具 |
| `integrations` | 跨平台串接 | Webhook、Apps Script、信箱／通訊軟體自動橋接流程 |
| `web-factory` | 靜態工具站 | 零伺服器靜態網站、資料驅動批次建站模板與計算機工具 |
| `workflows` | 協作工作流 | 派工板設計、驗收閘門、一人團隊與日常作業標準化 SOP |

## 2. 項目類型（`type`）與儀表板計算邏輯

首頁「實戰儀表板」會自動讀取 `data/projects.json` 動態計算：

- **自動化系統數**：計算 `type === "system"` 的項目總數。
- **實戰腳本數**：加總所有項目的 `script_count` 數值。
- **免費開放工具數**：計算 `tier === "free"` 或 `has_free_guide === true` 的項目總數。
- **最近更新日**：優先讀取 `meta.last_updated`；若未填則自動取所有項目中最新的 `updated_at`。

## 3. `projects[]` 單筆物件欄位規範

| 欄位名稱 | 型別 | 必填 | 說明 |
| --- | --- | --- | --- |
| `id` | string | 是 | 全站唯一識別碼（kebab-case，亦用於 `localStorage` 閱讀進度紀錄） |
| `title` | string | 是 | 項目主標題（具體描述解決什麼問題，避免空泛行銷詞） |
| `subtitle` | string | 否 | 一句話補充說明 |
| `category` | string | 是 | 對應主分類代碼（`scripts` / `integrations` / `web-factory` / `workflows`） |
| `category_label` | string | 是 | 卡片與篩選列顯示的中文分類名稱 |
| `type` | string | 是 | `system` 或 `script` 或 `free_tool` |
| `script_count` | number | 是 | 該項目包含的獨立腳本數量（無腳本填 `0`） |
| `tier` | string | 是 | `free`（純免費開放）或 `paid`（免費拆解＋付費原始碼包） |
| `has_free_guide` | boolean | 是 | 是否提供免費拆解文 |
| `status` | string | 是 | `ready`（已就緒）或 `coming_soon`（整理中） |
| `updated_at` | string | 是 | 最近更新日期（`YYYY-MM-DD`） |
| `time_saved` | string | 是 | 具體省時或降本效益一句話 |
| `pain_point` | string | 是 | 該自動化項目解決的真實工作痛點 |
| `summary` | string | 是 | 卡片摘要（建議 50–80 字） |
| `stack` | string[] | 是 | 技術棧標籤（建議 2–4 個） |
| `tags` | string[] | 否 | 搜尋用關鍵字標籤 |
| `content_path` | string | 否 | 對應 Markdown 拆解文相對路徑（如 `./content/xxx.md`） |
| `free_highlights` | string[] | 否 | 免費層重點列表（當 Markdown 尚未補齊時作為彈窗預覽） |
| `paid_deliverables` | string[] | 否 | 付費層交付內容清單 |
| `external_url` | string | 是 | Phase 1 外部交付頁連結（未核准上架前一律留空字串 `""`） |
