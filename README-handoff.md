# work-automation-playbook P1 草稿交接

日期：2026-12-24（Asia/Taipei）
來源：負責人 2026-12-24 第一版交付

## 已完成（草稿，未發布、未寫入公開儲存庫）

1. `content/gmail-to-discord-webhook-bridge.md`：P1 免費拆解文（痛點／架構／基礎步驟／踩坑／付費包內容），對應 projects.json 的 content_path。
2. `content/micro-tool-site-factory.md`：同上，含上線前 6 項品質閘門。
3. `content/multi-node-task-orchestration.md`：同上，純免費項目，含狀態機與去敏化檢查清單；角色用職稱描述，未寫入個人或帳號資訊。
4. `paid-package-copy-drafts.md`：三件付費原始碼包商品頁文案包裝；售價、售後、上架連結留空待 負責人 定案，external_url 維持空字串。
5. `docs/p2-card-thumbnail-visual-spec-draft.md`：P2 卡片縮圖視覺規範起草版。

## 依據

- docs/02：分類代碼、projects.json 欄位與 content_path 對應。
- docs/03：免費層四段結構、付費層交付三件套、Phase 1 external_url 規則。
- data/projects.json：四個 P1 項目的標題、痛點、free_highlights 與 paid_deliverables，未自行新增未驗證數字。

## 需要確認／決定

1. 部署驗證結果（本機與線上預覽）後，三篇 content 是否直接併入公開儲存庫，或等終審改稿。
2. 三件付費包售價、售後邊界、上架平台與順序（負責人 定案）。
3. P2 縮圖四分類強調色與產生器實作時機。

## 下一步

- 一審 → 終審 → 通過後寫入儲存庫並更新 projects.json 狀態（coming_soon → ready）與 last_updated。
- 未經 負責人 核准，不上架付費包、不填 external_url、不對外發布。
