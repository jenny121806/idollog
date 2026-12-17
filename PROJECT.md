# PROJECT.md — Idollog 專案規格書

## 網站核心頁面
1. 首頁（Home）：主視覺、本網站提供、2026/12–2027/01 追星搶票＆表演行事曆、焦點活動入口、投稿聯絡區。
2. 場館攻略（Venues）：各熱門場館座位視野、應援規範與散場動線。
3. 搶票指南（Tickets）：售票系統流程與搶票注意事項。
4. 進場準備（Prep）：必帶裝備清單與行前檢核。
5. 關於本站（About）：建站理念與經驗投稿入口。

## Firestore 資料庫設計（練習用測試資料）
- 集合名稱（Collection）：`events`
- 欄位規格（Fields）：
  - `title` (string, 必填)：活動名稱（例如：`測試活動：2026 冬季專場`）
  - `date` (string, 必填)：演出日期（格式：`YYYY-MM-DD`）
  - `venue` (string, 必填)：場館名稱
  - `type` (string, 必填)：活動類型（`concert` / `fanmeeting` / `award`）
  - `ticketUrl` (string, 選填)：售票頁面或官方連結
  - `isTest` (boolean, 必填)：標記是否為測試資料（固定設為 `true`）

## 驗收條件
- [ ] 可在網站成功新增一筆 `events` 測試資料並正確讀取顯示。
- [ ] 漏填 `title` 或 `date` 等必填欄位時，畫面能跳出錯誤提示。
- [ ] Firestore Security Rules 已設定條件，非完全開放讀寫。
- [ ] 手機版與電腦版排版皆正常顯示，無內容切邊。
