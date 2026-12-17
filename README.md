# Idollog — 追星生存指南

## 觀念筆記：上下文工程 vs. 駕馭工程
- **上下文工程（Context Engineering）**：把專案背景、設計需求、資料庫欄位規格整理清楚餵給 AI，讓 AI 知道「要做什麼」。
- **駕馭工程（Harness Engineering）**：透過規則檔（`AGENTS.md`）、驗收條件（`PROJECT.md`）與安全規則檢查，限制 AI 的行為並驗證產出，確保 AI「不會亂改、也不會做出有漏洞的東西」。

## 目前進度
- [x] 完成 Idollog 主視覺與 2026/12–2027/01 雙月追星行事曆（純 HTML/CSS 響應式版）。
- [x] 建立 `AGENTS.md`、`PROJECT.md`、`README.md` 專案規則與進度文件。
- [ ] 建立 Firebase 專案與 Firestore `events` 測試集合。
- [ ] 測試新增與讀取一筆測試資料，並檢查必填欄位錯誤訊息。
- [ ] 確認 Firestore Security Rules 非完全開放。
- [ ] 提交原型版本供第 12 週接續開發。
