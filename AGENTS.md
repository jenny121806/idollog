# AGENTS.md — Idollog 專案 AI 協作規則

## 專案規範
- 本專案為「Idollog 追星生存指南」網站，主要配色為黑（#1a1a1a）、白（#ffffff）、粉紅（#f25c84）。
- 嚴格禁止將任何真實個人資料（姓名、電話、學號、信箱、身分證字號）寫入程式碼或 Firebase 測試資料庫。
- 禁止使用會被 WordPress.com 過濾器阻擋的 `<script>` 標籤來寫純靜態展示區塊。

## 開發與檢查流程
1. 每次修改 UI 或排版後，必須檢查手機版（寬度小於 768px）是否出現破版、文字切邊或橫向捲軸。
2. 每次串接 Firestore 資料庫時，必須確認欄位名稱與 `PROJECT.md` 規格一致。
3. 禁止將 Firestore Security Rules 設定為完全公開讀寫（`allow read, write: if true;`）。
4. 每次完成功能後，需提醒使用者更新 `README.md` 進度並執行 Git commit。
